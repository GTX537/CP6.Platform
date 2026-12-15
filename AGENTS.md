# CP6.Platform 开发规则

## 本仓合同

- 公开 API 和包是跨仓合同。按[贡献规则](CONTRIBUTING.md)验证受影响的兼容性与架构，破坏性变化写明版本与迁移方式。生产者结果与各消费仓采用分别记录。
- [测试入口](TESTING.md)按影响选用，保留机器证据格式、真实失败和正式制品哈希。正式签名、发布与安全验收遵循 [P10](docs/P10-RELEASE-GOVERNANCE.md)。
- 本仓目标为 `main`。已批准窗口内一次真实 START 后继续同范围工作。范围、依赖、共享资源或授权变化时重新协调。共享合同、项目依赖、同一模型或迁移及总台账串行维护。旧多对话 Handoff 流程须用户重新授权。
- [按影响验证](https://github.com/GTX537/CP6/blob/main/docs/development/verification-by-impact.md)，覆盖受影响回归，复用同输入证据，完整 diff 一次审查。保留权限、租户、精度、库存、幂等并发、合同及迁移专项门禁。新增数据库开发与本地验收仅用 PostgreSQL，保留 TenantId、授权和事务语义，schema 不能替代权限隔离。不写实现镜像测试，不以用例、静态断言或证据数量作为交付目标，不重复复制报告、哈希清单、逐文件回执或整套证据。

## 四仓协作

按 [Main 规则](https://github.com/GTX537/CP6/blob/main/AGENTS.md)执行。核实两仓 `origin` 与远端目标，只读用 `git show`、`git diff`。在安全、权限与项目约束内，用户当前指令优先于 skill。

- Claude 总控仅通过 Codex CLI 派发，桌面端不执行同一卡。[Main 台账](https://github.com/GTX537/CP6/blob/main/docs/development/roadmap.json)是唯一状态来源。Main／CRM 每线一次一卡，互斥资源不重叠。CRM 线无可开工卡时，Main 可按 CP6 工作区政策借用 DEV-2，最多 3 卡并行，互斥资源不重叠。
- 四仓合计 3 个开发席位和 1 个集成席位，含文档、总控与 Handoff。按[工作区政策](https://github.com/GTX537/CP6/blob/main/docs/development/worktrees/POLICY.md)只用登记的 Local 席位，关闭自动建树。写入前 `status`、`start`，续接 `resume`，跨仓先 `bind`。满额排队，超额须用户批准。保留他人文件，不抢占。
- 每卡每仓从最新核实目标开一个分支、一个 PR，只暂存本任务文件。普通验证在本地做。推送、PR 与合并前核对两侧工作流事件、过滤、路径及依赖。运行或重跑 Actions 须先说明范围和预计分钟数并获用户新的明确授权。
- 总控独立复核通过后推送、创建 Draft PR 并 `record-pr`。仅改文档、台账或证据的 PR 满足 Main 合并要求后可由总控合并，含产品代码的 PR 逐个经用户确认。发包、部署和真实库迁移逐次报批。禁止改变或绕过保护、强推和重写共享历史。
- 核对远端采用和必要冒烟，按政策 `finish`，仅按已授权的精确条件清理分支。一份报告列改动、验证或复用来源、缺口、分支处置、工作区状态与席位释放。暂缓写原因、保存位置及恢复动作。
