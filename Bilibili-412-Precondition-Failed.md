# B 站下载报 HTTP 412 Precondition Failed

## 现象

下载 B 站视频（`b23.tv` 短链）时，yt-dlp 在**第一个请求**上就失败：

```
[generic] Extracting URL: https://b23.tv/XXXXXXX
[generic] XXXXXXX: Downloading webpage
ERROR: [generic] XXXXXXX: Unable to download webpage: HTTP Error 412: Precondition Failed
```

特征：

- 报错的是 `[generic]` 而非 `[BiliBili]` —— 失败发生在请求短链本身、**还没跳转到 bilibili.com**，与 B 站提取器、格式选择、会员限制均无关。
- 无重试即判失败：yt-dlp 默认只对 5xx 和 429 重试，**412 不在重试列表内**，任务直接进 `.fail`。

## 根因

**开启代理后，流量经境外节点出站，B 站风控对境外 IP 返回 412。**

412 是 B 站 WAF 的风控拒绝码，并非标准语义的"前置条件失败"。关闭代理直连即可正常下载。

### 排查中被否定的两个假设

记录下来避免重复走弯路：

**假设一：瞬时风控/请求突发。** 曾怀疑是字幕预检导致每个任务的提取请求量翻倍所致。该问题确实存在并已修复（见下），但**它不是 412 的原因** —— 事后用完全相同的配置重跑同一 URL 可正常下载。

**假设二：GeoIP 库过期漏判。** 曾怀疑旧 `Country.mmdb` 未覆盖 B 站的 CN IPv6 网段，导致 `GEOIP,CN,DIRECT` 未命中而落到代理。**实测证伪** —— 新旧库对 B 站 IP 的判定完全一致：

| IP | 说明 | 旧库 | 新库 |
|---|---|---|---|
| `240e:95d:...` | bilivideo.com IPv6 | cn | CN |
| `240e:97c:...` | www.bilibili.com IPv6 | cn | CN |
| `111.51.x.x` | mcdn.bilivideo.cn IPv4 | cn | CN |

## 解决方案

需要**两侧同时改**，缺一不可。

### 一、代理侧：加入 B 站直连规则

在 mihomo `config.yaml` 的 `rules:` 中，**置于 `GEOIP` 规则之前**：

```yaml
  - DOMAIN-SUFFIX,bilibili.com,DIRECT
  - DOMAIN-SUFFIX,b23.tv,DIRECT
  - DOMAIN-SUFFIX,hdslb.com,DIRECT
  - DOMAIN-SUFFIX,biliapi.net,DIRECT
  - DOMAIN-SUFFIX,bilivideo.com,DIRECT
  - DOMAIN-SUFFIX,bilivideo.cn,DIRECT
  - DOMAIN-SUFFIX,bilicdn1.com,DIRECT
  - DOMAIN-SUFFIX,acgvideo.com,DIRECT
  - DOMAIN-SUFFIX,mountaintoys.cn,DIRECT
  - DOMAIN-KEYWORD,bilivideo,DIRECT
```

**`bilivideo` / `mountaintoys` 这几条不能省。** 网页与媒体不在同一域名下，实际下片的主机是：

```
cn-*-*.bilivideo.com:443
xy*.mcdn.bilivideo.cn:8082          # mCDN
*.edge.mountaintoys.cn:4483         # PCDN，域名与 bilibili 毫无字面关联
```

只写 `bilibili.com` 的后果是：网页能打开、元数据能取到，**一开始下载就失败**。

### 二、客户端侧：`socks5` 改为 `socks5h`

yt-dlp 配置中：

```
--proxy socks5h://<MIHOMO_HOST>:<PORT>
```

**为什么必须带 `h`：** `socks5://` 在**本地解析** DNS，只把裸 IP 交给 mihomo；mihomo 拿不到域名，上面的 `DOMAIN-SUFFIX` 规则**一条都匹配不上**，只能退回 `GEOIP` 兜底。`socks5h://` 让 mihomo 自己解析，域名规则才生效。

> 注意：若本机 DNS 未指向 mihomo，这一点尤其关键。

### 三、（可选）开启 GeoIP 自动更新

虽非本次根因，但可防止规则因库过期而漂移：

```yaml
geo-auto-update: true
geo-update-interval: 24
geox-url:
  mmdb: "https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/country.mmdb"
  geosite: "https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/geosite.dat"
  geoip: "https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/geoip.dat"
```

## 验证方法

改完重建代理容器后，用 mihomo 的 `/connections` API 确认**下载期间**的实际命中规则：

```bash
curl -s http://<MIHOMO_HOST>:9090/connections \
  | python3 -c "import json,sys; [print(c['metadata']['host'], c['rule'], c['chains']) for c in json.load(sys.stdin)['connections']]"
```

期望输出（关键是 8082/4483 这类 CDN 端口也走 DIRECT）：

```
xy*.mcdn.bilivideo.cn   8082   DomainSuffix bilivideo.cn   DIRECT
www.bilibili.com         443   DomainSuffix bilibili.com    DIRECT
api.bilibili.com         443   DomainSuffix bilibili.com    DIRECT
```

只做 `--simulate` 是**测不出来的** —— 它不碰真正下片的 CDN 主机，必须实际下载一段。

## 相关：字幕预检导致请求量翻倍

排查期间发现并修复的独立问题（非 412 根因）：

`downloader.py` 的 `probe_subtitle_fallback()` 会完整重跑一遍元数据提取，主下载随后再重复一次，使每个任务的提取请求量**翻倍**；且它显式传入 `--sleep-requests 0` 等参数，抵消了配置中 `-t sleep` 的限速。

已修复：

- 预检不再覆盖配置的 sleep 设置
- B 站字幕需登录，未配 cookie 时预检必然无结果，对该域名直接跳过，这类任务提取请求量减半

## 尚未实现

- **失败重试**：一次瞬时风控仍会直接判 `.fail`，建议加 `--retries` / 任务级退避重试
- **B 站 cookie**：配置后可解开 1080P60 与字幕的登录限制
