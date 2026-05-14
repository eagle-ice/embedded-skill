# 嵌入式 Agent Skill 使用说明

本仓库在 `.cursor` 下提供一套**嵌入式开发**相关的 Agent Skill：公共底座、主控路由、角色分工与运行环境约束。在 Cursor 对话中，请把这些 `.skill` 文件纳入上下文（或按项目约定启用），并按下列 **`@` 指令**驱动流程；模型应按 skill 维护逻辑上的 `variables.env`（`baremetal` | `linux` | `rtos` | 初始 `unset`）。

---

## 文件结构

| 路径 | 作用 |
|------|------|
| `.cursor/00-embedded-common-base.skill` | 通用编码铁律、输出格式、容错；`variables.env` 默认值 `unset` |
| `.cursor/01-embedded-master.skill` | 主控：触发词与 `@init` / `@task` / `@design` / `@code` / `@debug` / `@review` / `@git` 路由 |
| `.cursor/roles/architect.skill` | 架构：需求澄清、Mermaid 架构图、先 `.h`、状态机图 |
| `.cursor/roles/coder.skill` | 实现：按 `env` 加载 `envs/*.skill`，对照 `general_coding_standards` |
| `.cursor/roles/debugger.skill` | 调试：按 `env` 加载 `envs/*.skill`，分析日志/现象、根因与修复建议 |
| `.cursor/roles/reviewer.skill` | 审查：走通用铁律清单，🔴/🟡/✅ 分级输出 |
| `.cursor/roles/git-master.skill` | Git：约定式提交信息（`@git commit` 流程） |
| `.cursor/envs/baremetal.skill` | 裸机约束 |
| `.cursor/envs/linux.skill` | 嵌入式 Linux 约束 |
| `.cursor/envs/rtos.skill` | RTOS 约束 |

继承关系：`embedded-master` 与各 `roles/*`、`envs/*` 均继承 `embedded-common-base`；`coder` / `debugger` 在运行时加载 `../envs/{{env}}.skill`（`env` 与 `variables.env` 一致）。

---

## 推荐使用顺序

1. **`@init <env>`** — 设置环境：`baremetal`、`linux` 或 `rtos`。  
2. 大需求可先 **`@task [目标描述]`** — 拆步骤并标明后续用哪些 `@` 命令。  
3. **`@design [需求]`** — 架构与接口（需已 `@init`，否则主控要求先 init）。  
4. **`@code [描述]`** — 按已有 `.h` 等实现代码（需已 init）。  
5. **`@debug [现象/日志]`** — 诊断（需已 init）。  
6. **`@review [文件路径]`** — 静态审查（不强制 init；当前 reviewer 以**通用铁律**为主，需要对照某环境时可自行附上对应 `envs/*.skill` 或先 `@init` 后在说明里写清 env）。  
7. **`@git [commit|log|status]`** — 转交 `git-master`；其中 **commit** 流程在 skill 里写为分析 diff 并生成符合约定的 message。

---

## 各 `@` 指令说明（与 master 对齐）

| 指令 | 用法示例 | 说明 |
|------|----------|------|
| `@init` | `@init rtos` | 将 `variables.env` 设为指定值并确认 |
| `@task` | `@task 在 STM32 上实现 Modbus 从机` | 列上下文缺口、任务计划与「下一步一条命令」 |
| `@design` | `@design 传感器采样流水线` | 调 `roles/architect.skill`；`env == unset` 时先 `@init` |
| `@code` | `@code` 实现 sensor_hal.h 中的 read 系列 | 调 `roles/coder.skill` 并带上当前 `env` |
| `@debug` | `@debug 上电后 HardFault，寄存器如下…` | 调 `roles/debugger.skill` 并带上当前 `env` |
| `@review` | `@review src/driver/uart.c` | 调 `roles/reviewer.skill` |
| `@git` | `@git commit` | 调 `roles/git-master.skill` |

---

## 输出与编码约定（摘要）

来自 **common-base** 的约定包括：代码块须带语言标签；架构/状态机优先 **Mermaid**，不行则用 ASCII；严重级别 **🔴 Blocking / 🟡 Warning / ✅ Pass**；多阶段输出可用 `---` 分隔。编码侧强调：减少魔数、指针与边界、检查 API 返回值、合理使用 `volatile` / `const` / `static`、Doxygen 风格注释等（完整列表见 `00-embedded-common-base.skill`）。

---

## Git 提交约定（git-master）

格式：`Type(Scope): Subject`  

- **Types**：`feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`  
- **Scopes**：`hal`, `driver`, `app`, `linux`, `rtos`, `build`, `ci`

---

## 环境与角色如何配合

- **`@design`**：不直接写实现代码；先澄清实时性、RAM/Flash、功耗等，再分层图与 `.h`。  
- **`@code` / `@debug`**：会结合 **当前 `env`** 下的 `baremetal` / `linux` / `rtos` 规则（ISR、堆、POSIX/内核 API、RTOS 优先级与 FromISR API 等，见各 `envs` 文件）。  
- 若更换目标平台或 OS 类型，请重新 **`@init`** 以免约束混用。

修改 skill 时，请保持 **`triggers` 与 `protocols` 名称一致**（例如 `@task` 必须在 `protocols` 中有同名段落），以免文档与行为脱节。
