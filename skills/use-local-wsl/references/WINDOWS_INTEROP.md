# Windows 互操作

跨 WSL 与 Windows 路径及可执行文件时使用。WSL 身份见 skill 基本约定，Windows 身份见 `use-local-windows`。

## 文件系统与路径

- Ubuntu 根为 ext4，Linux 仓库与高频构建放 `/home/ark`；Windows 经 `\\wsl.localhost\Ubuntu\home\ark` 访问。
- Windows 盘挂载在 `/mnt/<letter>`（`ls /mnt` 发现）。跨侧路径一律用 `wslpath -w` / `wslpath -u` 转换，避免手拼。

## 跨侧调用

- **Windows 调 WSL 用户级工具**（`mise`/`node`/`uv`/`agy`/`herdr`）：使用登录壳（非登录 PATH 不含用户 shims）：
  ```text
  wsl.exe -d Ubuntu -e /bin/bash -lc "<command>"
  ```
- **WSL 调 Windows 可执行文件**：因 `appendWindowsPath=false`，使用绝对路径：
  - `/mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe`（接受 UNC 当前目录）
  - `/mnt/c/Windows/System32/cmd.exe`（拒绝 UNC 当前目录，需先 `cd /d C:\Users\38993 && <command>`）
  - `/mnt/c/Windows/explorer.exe`（打开 Linux 目录前先 `wslpath -w`）
  - `/mnt/c/Windows/System32/wsl.exe`

完成标准：本次跨侧路径均经 `wslpath` 转换，Windows 可执行文件均使用绝对路径调用。
