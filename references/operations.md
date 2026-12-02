# 使用、验证与回滚

更新后新任务加载时确认发现列表。默认允许按描述自动选择，也可输入 `$native-dev-workflow 修复……`。平台安装命令不修改全局 AGENTS；已有的工作流入口应保留。当前会话可按绝对路径显式读取，不把文件存在当作发现已验证。映射只影响新派发，不改变主 Agent 或已启动子代理。

本 Skill 自动发现开启（默认），不需要服务、数据库、依赖安装或角色变体。路由脚本是标准库 Python 3；`--role-config` 需要 Python 3.11+ 的 tomllib，建议使用 Python 3.11 或更新版本。

离线检查与路径定义分别见 [Windows 版](windows.md) 和 [macOS 版](macos.md) 的“运行路由与验证”，只执行实际主机对应的命令。
真实派发必须完成 [派发与审计协议](dispatch-protocol.md) 的路由、派发前检查和日志审计。保存实际 CLI 调用与退出码；脚本是本地检查，不是原生工具拦截器。
这证明结构化路由规则，不证明主 Agent 语义判断必然正确或真实子代理模型已生效。真实冒烟须单独完成原生派发→Executor→新上下文 Reviewer→主 Agent 检查实际文件与测试，绑定快照。不要为覆盖全部模型组合批量调用。

Skill 校验器需要 PyYAML，而路由运行不需要。平台文档中的 `uv run --no-project --with pyyaml` 为校验器提供隔离依赖，不修改全局 Python。保留各平台 Python 入口中的 `-X utf8`；不要修改系统区域或全局编码配置。

可配置 routing.json 中 families 下每系列的三个能力档、specialists 下的视觉专长设置和 max_fix_rounds。任务输入必须填主任务实际 `parent_model`，未知模型会拒绝派发；主任务切换系列后重新路由，升级保持同系列。修改映射必须先在当前工具/catalog 验证名称和推理支持，保留来源及运行证据。aliases 仅填已核验网关映射，不凭名称猜。无网关证据保持空映射、真实上游未知。

可选输入 `workload=general|visual_interaction`、`reasoning_need=normal|deep_comparison` 的默认值、适用范围及优先级以 [Skill 的评估与路由](../SKILL.md#评估与路由) 为准。`selection_rules` 解释实际选择过程，`tier` 为通用能力档，`requested` 与非空的 `dispatch` 给出最终模型和推理。新字段省略时保持通用路径，但 6 系列代码行为审查现在至少选 GPT-6.2 Sol 标准档。5.6 不应用新专长或 GPT-6.2 Sol 深度比较规则。视觉专长能力失败时先根据返回动作重评，保留同一份失败历史，再填写 general 并重新路由；不得手工修改 dispatch 绕过门禁。

Reviewer 任务可填写 `review_mode`，省略时为 `code`。其他选择为 `isolated_test` 或 `strict`，定义与权限门禁以 [Skill 的职责与权限规则](../SKILL.md#职责权限和上下文) 为准。分别记录代码审查结论、路由输出的 `review_isolation` 与尚缺的测试/发布条件；主 Agent 最终状态仍用通过、失败、部分完成或阻塞，不把某项审查通过扩展为全部条件满足。

拆分审查与测试时，`verification.required` 仅填写该子任务依赖项，`pending_verification` 保存整体尚缺且与该子任务无依赖的条件，例如 `["real_device", "isolated_test_environment"]`。不要把必要审查证据挪入 pending 来绕过门禁；主任务继续保留原始完整验收条件。

安装前备份将修改的本地规则。任务记录、配置备份和真实会话证据保留在仓库外，不公开凭据或个人路径；`references/evidence-path.txt` 为可选本地记录，已被 Git 忽略。验收证据绑定实际 commit 或文件哈希。

回滚前核验共享发现入口的类型和目标：Windows 检查 Junction 的 `LinkType`、`Target`；macOS 检查符号链接及 `readlink` 结果。只移除已确认的链接本身，不递归删除目标；然后将主版本移到 skills 目录外备存。操作前确认绝对路径范围并避免覆盖已有备份。重开任务，保留安装报告与文件哈希。若自行添加过 AGENTS 入口，只移除对应入口，不覆盖其他规则；平台安装命令不修改全局 AGENTS、模型设置或权限。
