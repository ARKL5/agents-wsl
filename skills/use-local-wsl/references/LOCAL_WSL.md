# 本机 WSL 配置、Secrets 与 Docker

点名 `.wslconfig`、`wsl.conf`、secrets、Docker 或重启/压盘时读。实时状态查 [`../scripts/query.sh`](../scripts/query.sh) `wsl` / `shell` / `docker`。

## 配置文件与意图

- Windows 侧：`C:\Users\38993\.wslconfig` ↔ `/mnt/c/Users/38993/.wslconfig`
- Linux 侧：`/etc/wsl.conf`

现行值以文件与 `query.sh wsl` 为准。关键意图（改前对照 live）：

- `.wslconfig`：`networkingMode=mirrored`、`autoProxy=false`、`dnsTunneling=true`、`nestedVirtualization=false`（AMD 7945HX + WSL 3.0.5 避免冷启动 `ERROR_INVALID_DATA`）；`[experimental]` 下 `autoMemoryReclaim=gradual`、`sparseVhd=true`（Ubuntu 已启用 sparse）；`processors` 少于宿主机逻辑核以留给 Windows 前台。
- `wsl.conf`：`systemd=true`、`interop.enabled=true`、`appendWindowsPath=false`。

## Shell Secrets

- `/home/ark/.env.secrets`（权限 `600`）是 WSL 用户 shell 凭据的单一来源，由 `~/.config/wsl-env.sh` 加载（`~/.bashrc` 与 `~/.profile` 引入）。systemd、Docker、Windows 应用各自管理凭据。
- 增删轮换时保持无关变量原样；客户端只引用 `${NAME}`；汇报仅列变量名与 set/unset，严禁回显值；改后用新登录壳与最小鉴权调用验证。

## Docker

- 原生 Docker Engine：客户端 `/usr/bin/docker`，socket `unix:///var/run/docker.sock`，Compose 插件 `docker compose`，用户 `ark` 在 `docker` 组。
- `docker pull` 是否走代理由 daemon drop-in 决定，独立于当前 shell（落点见 [NETWORK_PROXY.md](NETWORK_PROXY.md)）。

## 变更生效与压盘

- 修改 `.wslconfig` 或 boot/interop 通常需重启发行版；WSL 内 agent **不得**自行执行 `wsl --shutdown`，须先取得用户明确中断授权。
- 压盘（点名执行）：取得中断授权后在 Windows 侧停止发行版，对 `ext4.vhdx` 执行 `diskpart compact`，勿压 swap VHDX。若发行版卡在 `Stopping`，重启 `WSLService`，切勿 `unregister`。

完成标准：本次涉及的 `.wslconfig`、`wsl.conf`、secrets 或 Docker 项已用 `query.sh` 核对并与变更一致；除非已取得中断授权，发行版保持运行。
