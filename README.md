# toBeStronger

一个可迁移的 Codex 技术复盘 Agent。从真实工作记录中提炼简历成果、技术面试案例和可复用工程经验，按周归档，有新证据时更新年度案例。

## 在新电脑上使用

1. 在 Codex 中打开项目目录。仓库内的 `.agents/skills/technical-career-review` 提供复盘规则，`agent/daily-review.md` 是执行入口。
2. 把 `config/review.example.toml` 复制为同目录的 `review.local.toml`。按中文注释填写时区、职业目标、授权资料源和归档位置。配置中的相对路径以配置文件所在目录为基准。
3. 在 Codex 对话中输入「读取 `agent/daily-review.md`，按 `config/review.local.toml` 执行一次每日技术复盘」。检查输出引用的证据与写入的位置。
4. 如需自动运行，在 Codex 中要求「每天在指定时间执行这个项目的每日技术复盘，使用 `config/review.local.toml`」。在新电脑上设置当地时区、项目目录及期望时间，例如北京时间 18:30。

## 文件怎样更新

- 周归档以周一为起点，包含当月 1 日的周为第 1 周。文件名如 `m11w3-精华提炼.md`，同一日期重跑时补充原小节。
- 年度素材按项目和问题归并。新的判断、验证及结果附日期和证据定位。旧证据与待验证事项保留。
- 有部分资料可读时会说明覆盖范围。归档失败时记录待同步状态，重跑可补齐。
- 如需跨电脑续接，另行迁移你自己的归档和配置，并按新路径调整。仓库里的示例配置不需要凭据。

## GitHub 简介

A portable Codex agent that turns verifiable work records into résumé bullets, interview stories, and reusable engineering practices, with weekly archives and an evolving annual portfolio.