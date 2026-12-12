---
name: herdr
description: 在 Herdr 窗格内检查或控制窗格、标签页、工作区、远端机器及其他 Agent。
disable-model-invocation: true
---

# Herdr

操控当前 Herdr 会话或已保存的远端机器。命令语法、状态语义与安全边界以本机已安装二进制输出的权威说明为准，不在此缓存静态副本：

1. **确认窗格上下文并加载实时说明。** 执行：
   ```bash
   test "${HERDR_ENV:-}" = 1 && herdr --skill
   ```
   若 `HERDR_ENV=1` 不成立，立即告知当前不在 Herdr 受管窗格内并停止，绝不从外部操控聚焦中的会话；切勿直接裸跑 `herdr`（会启动或附着交互式 TUI）。
2. **按实时说明执行操作。** 严格遵循 `herdr --skill` 输出的 ID 解析规则、窗格布局约定、`--no-focus` / `--current` 保护以及跨机 `--machine <label-or-id>` 前缀要求完成任务。

完成标准：所请求的 Herdr 检查或控制动作已依据命令返回的 JSON 状态核实完成，且未改动无关窗格、工作区或用户焦点。
