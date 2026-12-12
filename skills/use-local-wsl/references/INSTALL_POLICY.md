# 安装策略与通道

WSL 侧包管理器分工、安装落点与白名单。实时版本与状态查 [`../scripts/query.sh`](../scripts/query.sh) `python` / `node` / `tools`。缺少项目已声明的运行时时，在该项目目录内执行 `uv python install` 或 `mise install`。

## 分工

| 类别 | 管理器 | 落点 |
| --- | --- | --- |
| Python 运行时、项目环境、锁文件 | `uv` | 项目 `.venv` / `uv.lock` / `.python-version` |
| 独立 Python CLI | `uv tool` | `~/.local/bin` |
| Node 与其他非 Python 运行时 | `mise` | `~/.config/mise/config.toml` |
| Node 项目包管理器版本 | `package.json` 的 `packageManager`（由 mise 读取） | 项目内 |
| 项目构建/测试/格式化 | 项目依赖 | 该项目锁文件 |
| 用户级 Node CLI（白名单） | 当前 mise Node 上的 `pnpm -g` | `~/.local/bin` |
| 官方安装器独立 CLI | 各自官方安装器 | 见下表 |
| 系统组件、编译工具链、原生库 | `apt` | 发行版 |
| 一次性临时命令 | `pnpm dlx` / `uvx` / `mise exec` | 用完即走 |

- Python 仅由 `uv` 管理；`/usr/bin/python3` 仅承载发行版包。`/usr/local/bin/uv` 是供非登录 PATH 调用的入口。
- Node 项目包管理器固定 `pnpm`（锁文件 `pnpm-lock.yaml`）；非 Node 项目的既有工具链与锁文件保留。
- `mise` `auto_install` 与 `uv` `python-downloads` 以本机配置为准（`query.sh` 现查）。

## Node

- 用户级默认跟随 LTS 线（`mise latest node@lts`）。`.nvmrc` / `.node-version` 由 `mise` 读取，项目文件原样保留。
- WSL 的 `pnpm` 由 `mise` 管理；Corepack 保持未启用（缺失或随 Node 附带均正常）。
- 用户级 Node CLI 走 `pnpm -g`，全局 bin 固定 `~/.local/bin`（`pnpm config set -g globalBinDir ~/.local/bin`）。当前全局白名单为空；有明确需求时再用 `pnpm add -g <pkg>`（按需 `pnpm approve-builds -g <pkg>`）。
- Node 前缀仅保留随 Node 自带的 `npm` / `corepack`。

## 独立 CLI（官方安装器）

| 命令 | 通道 | 落点 |
| --- | --- | --- |
| `agy` | 官方安装器，`agy update` | `~/.local/bin/agy` |
| `herdr` | 官方安装器，`herdr update` | `~/.local/bin/herdr` |

## 其他运行时与系统包

- **Java 等其他语言**：按需在项目内用 `mise` 声明并安装；发行版依赖带入的 `openjdk-*-jre-headless` 保持原样。
- **Docker**：原生 Docker Engine（`apt`）。
- **Chrome**：`google-chrome-stable`（`apt`，Google 源），启动器规则见 [BROWSER_ROUTING.md](BROWSER_ROUTING.md)。

## 卫生

- 家目录下仅含顶层 `skills/` 的产品点目录，确认属安装器残留后再删（保留 `~/.agents`）。
- 清理 `/usr/local/bin` 与 `/usr/local/lib/docker/cli-plugins` 中指向已卸载软件的断链。
- 用户点名清理时可移除用户级 pip 安装树，与项目 `.venv` 及 `apt` 包分开处理。

完成标准：本次安装或调整通道的工具，其管理器与落点均符合本文件；新增常规工具或运行时已在此声明。
