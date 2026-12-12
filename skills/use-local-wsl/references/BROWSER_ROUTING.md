# WSL 浏览器路由

实时环境变量、mime 默认项与 Chrome 包状态查 [`../scripts/query.sh`](../scripts/query.sh) `browser`。

## 边界

- **交互式 WSL shell / mime / CLI 登录认证**：使用已登录的 WSL Google Chrome profile `ARK`（同步开启、扩展同步关闭）。
- **浏览器自动化**：始终使用工具独立隔离的 profile，禁止触碰 `ARK`。

## 启动器与默认项

- 优先调用 `/usr/local/bin/wsl-chrome`（自动加载 `~/.config/proxy-env.sh` 并映射代理参数后启动 `/usr/bin/google-chrome-stable`），而非直接调 Chrome 二进制。
- `$BROWSER` 与 xdg mime（HTTP/HTTPS/HTML）保持指向 `wsl-google-chrome.desktop`。
- 仅在用户点名 Windows Chrome 时调用 `/usr/local/bin/windows-chrome`（本地文件先用 `wslpath -w` 转换）。

完成标准：交互式 mime 仍指向 `wsl-google-chrome.desktop`（在该层入范围时），`/usr/local/bin/wsl-chrome` 仍携带代理配置，自动化未触碰 `ARK`。
