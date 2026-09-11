<h1 align="center">PyYoutubeDL Wiki</h1>

<p align="center">
  基于 yt-dlp 的视频/音频下载服务 —— Web 管理界面、自动下载、WebDAV 远程上传<br>
  <a href="https://github.com/falconchen/PyYoutubeDL">仓库主页</a> ·
  <a href="https://github.com/falconchen/PyYoutubeDL#快速开始">快速开始</a> ·
  <a href="https://github.com/falconchen/PyYoutubeDL#配置说明">配置说明</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-Web-000000?logo=flask&logoColor=white">
  <img alt="yt-dlp" src="https://img.shields.io/badge/yt--dlp-downloader-FF0000">
  <img alt="Supervisor" src="https://img.shields.io/badge/Supervisor-进程管理-2E8B57">
</p>

---

这里收录**排查记录**和**运维经验** —— 侧重那些踩过的坑和被证伪的假设，
日常使用说明请看仓库的 [README](https://github.com/falconchen/PyYoutubeDL#readme)。

## 📚 页面索引

### 🔧 故障排查

| 页面 | 内容 |
|---|---|
| [B 站下载报 HTTP 412](Bilibili-412-Precondition-Failed) | 代理经境外节点出站触发 B 站风控。含 mihomo 分流规则、`socks5h` 的必要性，以及两个被证伪的假设（瞬时风控、GeoIP 库过期）。 |

### 🚀 部署与运维

| 页面 | 内容 |
|---|---|
| [从 systemd 迁移到 Supervisor](从-systemd-迁移到-Supervisor) | 为什么 `Type=oneshot` 等于没在管进程；守卫脚本让未启用的服务停在 `EXITED` 而非 `FATAL`；以及实际执行时踩到的 8 个坑。 |

## 🏗 架构速览

项目由若干独立进程组成，**通过文件系统通信**而非消息队列：

```mermaid
flowchart LR
    U([用户]) -->|提交链接| A["app.py<br/>Flask Web"]
    P["playlist_monitor.py<br/>播放列表监控（可选）"] -->|轮询下发| URLS
    A -->|写入任务文件| URLS[("urls/")]
    URLS -->|watchdog| D["downloader.py<br/>调用 yt-dlp"]
    D -->|完成文件| FILES[("files/")]
    FILES -->|watchdog| W["webdav_uploader.py"]
    W -->|上传| R([WebDAV 远程存储])
```

任务文件的生命周期：

```mermaid
stateDiagram-v2
    [*] --> txt: Web 端提交
    txt --> downloading: 下载器接管
    downloading --> ok: 成功
    downloading --> fail: 失败
    ok --> [*]
    fail --> [*]
```

首字符决定下载模式：`v` = 视频，`a` = 音频。

| 进程 | 职责 | 是否可选 |
|---|---|---|
| `app.py` | Web 界面与 API | 必需 |
| `downloader.py` | 监控 `urls/`，调用 yt-dlp 下载 | 必需 |
| `ai_summary_worker.py` | AI 内容总结 | 配置 AI 接口后启用 |
| `webdav_uploader.py` | 监控 `files/`，上传至 WebDAV | 开关控制 |
| `playlist_monitor.py` | 轮询 YouTube 播放列表下发任务 | 配置 OAuth 后启用 |

## 🔗 仓库内文档

- [docs/supervisor-migration.md](https://github.com/falconchen/PyYoutubeDL/blob/master/docs/supervisor-migration.md) —— Supervisor 切换步骤、风险清单与回滚
- [docs/ios-background-playback.md](https://github.com/falconchen/PyYoutubeDL/blob/master/docs/ios-background-playback.md) —— iOS 后台播放支持

---

<sub>发现问题或有补充，欢迎提 <a href="https://github.com/falconchen/PyYoutubeDL/issues">Issue</a>。</sub>
