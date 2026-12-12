# Pi 工作流与角色配置

由主 Pi 实施；只有需要独立调查、审查或比较方案时才启动只读子进程。以下是 Pi 的默认分工，不是 Codex 的能力档，也不会因加载技能而修改个人设置。

| 角色 | provider | 模型 | thinking | 交付 |
| --- | --- | --- | --- | --- |
| 主 Pi | `openai` | `gpt-6.2-sol` | `medium` | 实施、组合验证和最终验收 |
| Explorer | `openai` | `gpt-6.2-sol` | `low` | 入口、调用链、文件证据和未确认的假设 |
| Reviewer | `openai` | `gpt-6.3-astra` | `high` | 对指定提交或文件快照的独立审查，列出缺陷、影响和未覆盖项 |
| Advisor | `openai` | `gpt-6.3-astra` | `xhigh` | 比较候选方案，给出推荐及能区分它们的验证方法 |

先用 `pi --offline --list-models` 核对本机目录。目录列出模型不等于账号能成功请求。用户明确指定的组合优先；模型或强度不可用就报告，不静默替换。若要给新主会话设默认值，只修改 Pi 设置中的 `defaultProvider`、`defaultModel`、`defaultThinkingLevel`；不要覆盖整个设置文件。

调用链不清时交给 Explorer，找到能解释现象的入口和数据流就停止。已有证据仍支持多个解释时交给 Advisor，要求给出能区分它们的最小验证。主 Pi 负责实现。产物稳定后由未参与方案或实现的 Reviewer 对照原需求检查。缺少日志或权限时先报告缺口。

## 派发与验收

1. 主 Pi 检查适用规则、Git 状态和现有差异，确定改动范围和验收条件。默认自己实现，不为凑齐角色而派发。
2. 给子进程一份独立提示：角色、原始需求、验收条件、允许读取的路径和停止条件；审查时附受审提交或 SHA-256 清单。禁止读取凭据、密钥与无关会话。
3. 从表中取值，显式传 `--provider`、`--model`、`--thinking`。若本机已安装 `pi-read-agent.py`，用其 `--cwd`、`--prompt-file` 和唯一的 `--output` 路径启动；该脚本不是 Pi 内置命令。没有此封装时，可直接在任务目录启动独立 Pi CLI，如下例。提示通过标准输入提供；留证时将标准输出保存到新 JSONL 文件，不覆盖旧记录。

   ```powershell
   Get-Content -Raw -Encoding utf8 .\review-prompt.txt | pi --offline --print --mode json --no-session --no-extensions --no-skills --no-prompt-templates --no-themes --no-context-files --no-approve --tools read,grep,find,ls --provider openai --model gpt-6.3-astra --thinking high
   ```

4. 只读工具限制写入，不构成文件读取范围沙箱。主 Pi 核对 JSONL 中的完成或错误状态、实际可观察的模型字段与审查结论；不可观测的值写未知，不能以请求参数代替运行结果。
5. 行为变更在交付前由未参与实现的 Reviewer 审查最终快照，高风险变更在提交前审查。快照变化后重新核验受影响范围。主 Pi 完成组合验证，区分已验证、未验证和残余问题；没有独立进程时不能把自审标为独立审查。
