# 本机 WSL 网络代理

代理端口与监听状态一律现查，不写死在文档里；本文件固定配置落点与排查顺序。

## 现查端点与 `no_proxy` 边界

- 运行 [`../scripts/query.sh`](../scripts/query.sh) `network` 获取当前端口与各层落点，并确认 `~/.config/wsl-env.sh` 仍加载 `~/.config/proxy-env.sh`（由 `~/.bashrc` / `~/.profile` 引入）。
- `no_proxy` / `NO_PROXY` **仅包含** `localhost`、`127.0.0.1`、`::1`。WSL 出网进 Clash mixed 口，国内直连由 Clash 规则分流，不在 `no_proxy` 中维护域名列表。

## 各层配置落点

| 消费方 | 配置落点 |
| --- | --- |
| Shell | `~/.config/proxy-env.sh`（经 `~/.config/wsl-env.sh`） |
| APT | `/etc/apt/apt.conf.d/80proxy` |
| Git HTTP(S) | 默认继承 shell；无则查 `git config` |
| GitHub SSH | `~/.ssh/config`（`ProxyCommand` / `nc -x`） |
| Node | 继承 shell（可配 `NODE_USE_ENV_PROXY`） |
| Docker daemon | `/etc/systemd/system/docker.service.d/http-proxy.conf`（独立于 shell） |
| WSL Chrome | `/usr/local/bin/wsl-chrome`（见 [BROWSER_ROUTING.md](BROWSER_ROUTING.md)） |
| WinINet / WinHTTP | Windows 侧独立现查 |

Shell 有代理不能代表 systemd / Docker / 构建环境已走代理。WSL userland 各层自配 mixed 口，不走 Windows Mihomo TUN；关闭 `.wslconfig` `autoProxy` 后需重启发行版才完全生效。

## Fake-IP 与 SSRF 报错

Clash Fake-IP 会把公网域名解析到 `198.18.0.0/15`。直接把域名交给 mixed 口的客户端正常；先本地解析再拦截“私网 IP”的工具即使代理健康也会报 SSRF。

遇到 `198.18.0.0/15` 或 SSRF 报错时：

1. 用 `curl` 经现查到的 mixed 口请求同一 URL，先确认代理链路本身正常。
2. 判定为 Fake-IP 撞上该工具的 SSRF 列表，而非代理故障。
3. 在该工具自身的允许列表处理，不要改动全局 `no_proxy`。

完成标准：本次核对过的出网层落点与 `query.sh network` 端口一致；出现 `198.18.0.0/15` 或 SSRF 报错时，已对照同一 URL 经该 mixed 口的 `curl` 结果。
