Welcome to the PyYoutubeDL wiki!

## 故障排查

- [B 站下载报 HTTP 412 Precondition Failed](Bilibili-412-Precondition-Failed) —— 代理经境外节点出站触发 B 站风控；含 mihomo 分流规则、`socks5h` 的必要性，以及两个被证伪的假设。

## 部署与运维

- [从 systemd 迁移到 Supervisor](从-systemd-迁移到-Supervisor) —— 为什么 `Type=oneshot` 等于没在管进程；守卫脚本让未启用的服务停在 `EXITED` 而非 `FATAL`；以及实际执行时踩到的 8 个坑（PATH 里的 deno、`set -e` 撞上 `supervisorctl status` 的返回码、`[group:]` 改掉寻址方式等）。
