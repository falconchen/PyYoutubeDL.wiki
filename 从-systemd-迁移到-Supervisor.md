# 从 systemd 迁移到 Supervisor

记录一次把本项目的 5 个常驻进程从 systemd 切到 Supervisor 的完整过程，重点是实际
执行时踩到的坑 —— 这些在方案设计阶段基本都没预料到。

## 动机：原来的 systemd 方案等于没在管

原先的 `pyyoutubedl.service` 是这样的：

```ini
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/bash /path/to/runner.sh
```

而 `runner.sh` 用 `nohup` 把 5 个进程扔到后台后自己就退出了。于是：

| 现象 | 原因 |
|---|---|
| `systemctl status` 永远是 `active (exited)` | oneshot 跑完就结束，`RemainAfterExit` 只是让状态停在 active |
| 单个 worker 崩溃不会被拉起 | systemd 根本不认识这些 nohup 出来的进程 |
| 无法按服务粒度 start/stop | 整个 unit 只有一个 ExecStart |
| `journalctl -u` 里几乎没内容 | 进程的 stdout 早已脱离 unit |

**关键认知**：`Type=oneshot` + 后台 fork 的组合，systemd 只是个开机触发器，不是进程管理器。
真要用 systemd 管，得每个服务一个 `Type=simple` unit；既然要拆 5 个 unit，不如用
Supervisor —— 它本来就是干这个的。

## 设计要点

### 可选服务：EXITED 而不是 FATAL

项目里 ai / webdav / playlist 三个 worker 受 `config.json` 开关控制，未配置时不该启动。
Supervisor 没有条件启动能力，直接配 program 会让未启用的 worker 反复退出并最终 FATAL —— 
状态面板上一直挂着红色，掩盖真正的故障。

做法是加一层守卫脚本，先读配置判定：

- 已启用 → `exec` 对应 worker（用 `exec`，让 supervisor 托管的 PID 就是 worker 本身）
- 未配置 → 退出 10
- 开关关闭 → 退出 11

配合：

```ini
autorestart=unexpected
exitcodes=0,10,11
```

**这里有个不明显的坑**：`exitcodes` 和 `autorestart=unexpected` 只在进程 **RUNNING 满
`startsecs` 之后**才生效。守卫脚本若在 0.2 秒内就退出，supervisor 判定为「启动失败」，
走 BACKOFF → 重试 `startretries` 次 → **FATAL**，`exitcodes` 根本不参与判断。

解决办法是让守卫在「禁用」这条路径上先 `sleep` 过 `startsecs` 再退出。看着像凑数，
实际是让 supervisor 走完「RUNNING → 正常退出」的状态机，才能干净地停在 `EXITED`。

### 子进程必须整组收敛

downloader 会 fork yt-dlp，app 会 fork ffmpeg。不配这两项，停掉 program 后子进程变孤儿
继续跑：

```ini
stopasgroup=true
killasgroup=true
```

`stopwaitsecs` 也要按服务区分 —— 下载器和上传器给 60 秒收尾，Web 应用 15 秒够了。

## 实际执行时踩到的坑

### 1. `[group:]` 会改掉 supervisorctl 的程序名

原本想加个 group 方便整组操作：

```ini
[group:pyyoutubedl]
programs=pyyoutubedl-app,pyyoutubedl-downloader,...
```

一旦 program 属于某个 group，supervisorctl 就必须用 `group:program` 的形式寻址，
`supervisorctl restart pyyoutubedl-app` 直接失效。已有的运维脚本全部报错。

**结论**：除非一开始就按 group 设计寻址方式，否则别加。整组操作让运维脚本列全部
program 就行。

### 2. PATH 比想象中重要得多

最初把 PATH 写成标准目录就完事：

```ini
environment=PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
```

迁移前对比了一下实际运行中进程的环境（`tr '\0' '\n' < /proc/<pid>/environ`），
发现原有 PATH 里还有 `/root/.deno/bin`。

**这个不能丢** —— 新版 yt-dlp 会自动探测 PATH 上的 JS runtime（deno）来解 nsig / PO
token。漏掉它，YouTube 下载可能直接失败，而且报错形式跟 PATH 毫无关系，极难联想。

同理 `app.py` 里直接以 `"ffmpeg"` 调用外部程序，也依赖 PATH。

**建议做法**：迁移前先 dump 一份现役进程的环境变量作为基准，别凭空写 PATH。

顺带把 `LANG=en_US.UTF-8` 也显式带上 —— downloader 用 `universal_newlines=True` 逐行读
yt-dlp 输出，其中包含中文标题。（Python 3.7+ 有 PEP 538 locale 强制，实测影响不大，
但显式声明成本为零。）

### 3. 旧的停止脚本会和 Supervisor 互相打架

项目原有的 `stop.py` 是按 cmdline 扫描进程来杀的。迁移后如果还有人执行它：

- `stop.py` 杀掉进程 → supervisor 立刻拉起 → 表现为「怎么都杀不掉」
- `runner.sh restart` 更糟：`nohup` 再起一套脱离 supervisor 的进程，两套抢同一个端口
  和同一批任务文件

**必须在文档里显式警告**，光靠「以后别用了」的口头约定不够。

### 4. 安装脚本自己踩了 `set -e`

写了个幂等的安装脚本，里面探测 program 状态：

```bash
state=$("$SUPERVISORCTL_BIN" status "$program" | awk '{print $2}')
```

**`supervisorctl status` 对非 RUNNING 的 program 返回 3**（RUNNING 才返回 0）。
配合 `set -euo pipefail`，脚本在探测到那个 `EXITED` 的 playlist-monitor 时就静默中断了，
后面的汇总输出全没执行。

更隐蔽的是：第一次「幂等测试」看起来是通过的 —— PID 确实没变。但那是因为脚本提前退出了，
根本没走到会改变状态的步骤。**输出截断本身就是信号**，别只看结果对不对。

修法是 `|| true` 兜住。

### 5. 幂等脚本重跑时会误杀进程

安装脚本里有一步是「停掉 systemd 并用 `stop.py` 兜底清理残留」。迁移完成后再跑一次脚本，
这一步就会把 supervisor 正在托管的进程全杀掉（随后被拉起，造成无谓重启）。

修法是先判断 systemd unit 是否还 enabled/active，已经迁移过就跳过整个清理步骤。

**教训**：写「幂等」脚本时，要区分「首次迁移」和「重复执行」两种语境下同一步骤的含义。

### 6. `core.fileMode=false` 让新脚本丢了可执行位

仓库设了 `core.fileMode=false`（这台机器的文件系统给所有文件都带 owner 执行位，不设成
false 的话 git 会把每个文件都报成变更）。副作用是新增的 `.sh` 被记成 `100644`。

Supervisor 的 `command=` 直接指向脚本，非可执行 → 克隆到别的机器上起不来。

单独标记即可，不要去动 `core.fileMode`：

```bash
git update-index --chmod=+x path/to/script.sh
```

**验证方式**（比看本地 `ls -l` 可靠）：

```bash
git archive <branch> path/ | tar -x -C /tmp/check && ls -l /tmp/check/path/
```

### 7. 日志目录撞名

supervisor 的 `stdout_logfile` 一开始想直接放项目的 `logs/`，但项目自己的日志模块已经
在那里写 `downloader.log`，且代码里有 `glob("downloader.log*")` 供任务日志接口读取。
撞名会让接口读到 supervisor 的输出。

放到 `logs/supervisor/` 子目录解决。

### 8. Flask debug 的 reloader 与 supervisor 语义冲突

`FLASK_DEBUG=true` 时 Werkzeug reloader 会 fork 子进程，supervisor 只认父 PID；而且
部署改动文件会触发 reloader 自重启，和 supervisor 的重启语义打架。迁移时一并关掉。

有意思的是，改 `config.json` 的那一刻就现场演示了这个问题 —— 运行中的 app 子进程被
reloader 换掉了。

## Web 面板

Supervisor 自带 Web 面板，加一段配置即可：

```ini
[inet_http_server]
port=127.0.0.1:9002
username=admin
password={SHA}<密码的 sha1 十六进制>
```

几个注意点：

- **必须重启 supervisord 本身**（`systemctl restart supervisor`），`reread` / `update`
  不会创建监听套接字。而重启会连带重启所有 program —— 操作前先确认没有进行中的任务。
- **配置要独立成 include 文件**放 `/etc/supervisor/conf.d/`。写进发行版自带的
  `supervisord.conf` 会在 apt 升级时被覆盖；写进被安装脚本渲染的 program 配置文件里
  则会被下次渲染覆盖。
- **`port` 只接受一个值**，不能列多个地址，也不能写两个 `[inet_http_server]` section。
  机器有多个网段时，绑具体地址就只有那一个网段可达；要覆盖多个网段只能用 `*:9002`，
  代价是连同所有 docker 网桥（`172.16.0.0/12`）一起监听 —— 本机每个容器都能访问面板。
  这是绑定方式本身的限制，没有第三条路，只能权衡或自行用防火墙限制来源。
- **面板权限等同 root 操作服务**（能启停进程、读取任意日志），而 supervisor 只提供
  HTTP Basic Auth、不支持 TLS。省略 `username` / `password` 即为完全无认证。
  最安全的做法是绑 `127.0.0.1` 再用 `ssh -L 9002:127.0.0.1:9002 <host>` 转发。
- 端口先确认空闲（`ss -lnt | grep 9002`），9001 常被 portainer 等占用。

`supervisorctl` 走 unix socket，不受面板配置影响。

## 迁移顺序（关键）

1. 确认没有进行中的任务（本项目是 `urls/*.downloading` 和 `files/*.uploading`）
2. `apt install supervisor` —— **用 apt 不要用 pip**，pip 装的 `supervisorctl` 在
   `/usr/local/bin`，而运维脚本通常按 `/usr/bin/supervisorctl` 写死
3. **`systemctl stop` 之后必须 `systemctl disable`**
4. 部署 program 配置 → `supervisorctl reread && update`

第 3 步是整个迁移最危险的地方：只 stop 不 disable，下次开机 systemd 和 supervisor 会
各拉起一套。两个 Web 应用抢同一个端口，两个 downloader 用 watchdog 盯同一个任务目录抢
同一个任务文件，会出现任务重复下载或直接失败。

另外 `supervisorctl update` 会按 `autostart=true` 自动拉起 program，其后再显式 `start`
会刷出一屏 `ERROR (already started)`。看着吓人，其实无害。

## 回滚

systemd 的 unit 和安装脚本都保留着，随时可以切回：

```bash
supervisorctl stop <所有 program>
rm /etc/supervisor/conf.d/<项目>.conf
supervisorctl update
systemctl enable --now <项目>
```

## 迁移后验证清单

光看 `supervisorctl status` 全绿是不够的，实测过这几项才算数：

| 验证项 | 方法 |
|---|---|
| 崩溃自愈 | `kill -9` 掉一个 worker，看是否被拉起 |
| 服务粒度控制 | 单独重启一个 program，确认其他 PID 不变 |
| 环境变量正确 | `tr '\0' '\n' < /proc/<pid>/environ`，重点看 PATH |
| 端到端功能 | 真正跑一次业务请求，而不只是看进程在不在 |
| 开机自启 | `systemctl is-enabled supervisor` 且原 unit 已 disabled |
| 脚本幂等 | 重跑安装脚本，确认 PID 不变**且脚本完整执行到结尾** |
