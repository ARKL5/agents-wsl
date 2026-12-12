---
name: use-local-wsl
description: 本机 WSL 任务：跨 Windows 路径/命令互操作、uv/mise/Node/pnpm/apt 工具链安装与升级、代理与 Fake-IP/SSRF 排查，或处理 .wslconfig/wsl.conf/secrets/Docker/WSL Chrome 时使用。
---

# 本机 WSL 操作规范

本机 WSL 约定与查询入口。实时版本、端口、路径与环境合同运行 [`scripts/query.sh`](scripts/query.sh)（`--help` 查看主题）。

## 按分支读取

| 任务分支 | 参考文档 | `query.sh` 主题 |
| --- | --- | --- |
| 跨 Windows 路径与 `.exe` 互操作 | [WINDOWS_INTEROP.md](references/WINDOWS_INTEROP.md) | |
| 包管理器、安装通道、Node/Python/工具 | [INSTALL_POLICY.md](references/INSTALL_POLICY.md) | `python`、`node`、`tools` |
| 升级候选或批量升级 | 本文件「升级」节 | 见升级节 |
| 点名 `.wslconfig`、`wsl.conf`、secrets、Docker、重启或压盘 | [LOCAL_WSL.md](references/LOCAL_WSL.md) | `wsl`、`shell`、`docker` |
| 代理、Fake-IP、SSRF 报错 | [NETWORK_PROXY.md](references/NETWORK_PROXY.md) | `network` |
| 点名 WSL Chrome / 浏览器路由 | [BROWSER_ROUTING.md](references/BROWSER_ROUTING.md) | `browser` |

## 基本约定

- 发行版 Ubuntu（WSL 2），用户 `ark`，家目录 `/home/ark`，代码根 `/home/ark/CODE`，skills 工作树 `/home/ark/.agents`（`agy` 从 `/home/ark/.agents/skills` 加载）。Windows 侧身份与规则见 `use-local-windows`。
- Linux 开发与仓库放 ext4（`/home/ark`）；调用 Windows 工具走绝对路径 `/mnt/c/.../*.exe` + `wslpath`；给用户打开网页或本地文件用 `wslview`。
- 中断或重启 WSL 发行版（含 `wsl --shutdown`）前必须取得用户明确授权。

## 升级

- 覆盖 [INSTALL_POLICY.md](references/INSTALL_POLICY.md) 声明的通道（含其中的 apt 包）；通道外软件由用户自行维护。
- 查候选运行 [`scripts/live-check-wsl.sh`](scripts/live-check-wsl.sh)（不刷新 APT 索引，候选可能滞后；自动维护仅汇报 `unattended-upgrades` 覆盖的安全源）。
- 仅当用户授权覆盖整个批量范围时运行 [`scripts/apply-wsl.sh`](scripts/apply-wsl.sh)（分两趟：root 跑 APT，再以 `ark` 跑 `mise`/`uv`/`agy`）。Windows 侧批量脚本见 `use-local-windows`。

完成标准：查询任务已跑完对应 `query.sh` 主题并汇报异常；变更任务已在目标环境执行并经 `query.sh` 或命令自检确认，异常与未验证范围已列出；本次加载的参考文档完成标准均已满足。
