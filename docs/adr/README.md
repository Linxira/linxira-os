# Architecture Decision Records (ADR)

本目录记录 Linxira OS 的**架构决策**：为什么这样设计、放弃了什么、后果是什么。
它不是任务清单，也不是路线图（路线图见 [`../ROADMAP.md`](../ROADMAP.md)），
更不是发布规范（见 [`../RELEASE_STANDARD.md`](../RELEASE_STANDARD.md)）。

## 记录什么

只记录**已经作出**的决策，且满足下列任一条件：

- 公共 API 或跨仓契约（CLI 入口、manifest 字段、事件/回执格式）
- 数据模型（catalog schema、状态文件、持久化格式）
- 安全与提权边界（polkit、密钥、签名、信任模型）
- 依赖、许可或上游来源的变更
- 不可逆迁移（仓库归属、发布链、`[linxira]` 仓库结构）
- 发布范围与口径（哪些产物算发布物、测试版与正式版的分界）

例行 bug 修复、实现细节重构、文案调整不写 ADR。没有决策可记录时，
本目录只有索引与模板两份文件，不建占位记录。

## 编号与命名

- 四位零填充序号 + kebab-case 摘要，扩展名 `.md`：`0001-use-boring-design.md`
- 序号一经使用不复用，即使该记录被拒绝或取代
- 标题短、动词开头、描述**选了什么**，而不是"关于 X 的讨论"

## 状态（Status）

| 状态 | 含义 |
|---|---|
| `Proposed` | 已提出、尚未批准。未决决策必须停在此状态，不得按已生效描述 |
| `Accepted` | 已批准并生效；代码或流程应与之相符 |
| `Rejected` | 已评估并明确否决；保留理由，避免重复讨论 |
| `Superseded by NNNN` | 被后续记录取代；旧记录不删除、不重写，只改状态并指向新记录 |
| `Deprecated` | 仍然存在但不再推荐，且没有替代决策 |

状态变更就地修改记录的 `Status` 行，并更新下方索引表；**不要**重写已 Accepted 记录的
Context/Decision 正文。

## 如何新增

1. 复制 [`template.md`](template.md) 为 `NNNN-kebab-case.md`，取当前最大序号 +1。
2. 填 Context（约束与事实）、Decision（选了什么）、Consequences（代价与收益）、
   Alternatives（认真评估过的其他选项及否决原因）。
3. 在下方索引表加一行；`Links` 指向相关代码、issue、manifest 或相邻 ADR。
4. 与它描述的改动同一个 PR 提交；先有决策再落地实现，不要让记录追着代码编故事。
5. 决策未定时保持 `Status: Proposed`。

## 索引

按下表补行（按编号升序）。

| 编号 | 标题 | 状态 | 日期 | 链接 |
|---|---|---|---|---|
| 0001 | 为仓库登记表增加 owner 与 deleted 生命周期 | Accepted | 2026-12-10 | [0001-registry-schema-owner-and-deleted.md](0001-registry-schema-owner-and-deleted.md) |
| 0002 | 废弃并归档 extendai-lab-cli、extendai-lab-Studio、linxira-pulse | Accepted | 2026-12-10 | [0002-deprecate-extendai-lab-and-pulse.md](0002-deprecate-extendai-lab-and-pulse.md) |
| 0003 | 为发布用 ISO 生成 detached PGP 签名 | Accepted | 2026-12-10 | [0003-sign-release-isos.md](0003-sign-release-isos.md) |
| 0004 | 将 Arch Linux ARM 版本标记为无限期耽搁 | Accepted | 2026-12-19 | [0004-defer-arch-linux-arm-edition.md](0004-defer-arch-linux-arm-edition.md) |
| 0005 | 在标准目标基线与 WSL 预装 Node.js、npm 和 Bun | Accepted | 2026-12-22 | [0005-node-npm-bun-baseline.md](0005-node-npm-bun-baseline.md) |
| 0006 | 桌面只预装 Zeta Terminal，Agent/IDE 由 Terminal 管理 | Accepted | 2026-12-27 | [0006-zeta-terminal-only-desktop.md](0006-zeta-terminal-only-desktop.md) |
| 0007 | 将 Bio SDK 与知识库改为选装软件 | Accepted | 2026-12-27 | [0007-optional-bio-sdk-and-handbook.md](0007-optional-bio-sdk-and-handbook.md) |
| 0008 | 废弃稿件采用 CC BY-NC-SA 4.0，正式稿件保留自有协议 | Superseded by 0010 | 2026-12-27 | [0008-deprecated-draft-cc-by-nc-sa.md](0008-deprecated-draft-cc-by-nc-sa.md) |
| 0009 | 明确 CC BY-NC-SA 4.0 废稿许可的商业使用边界 | Superseded by 0010 | 2026-12-27 | [0009-cc-by-nc-sa-commercial-use-boundary.md](0009-cc-by-nc-sa-commercial-use-boundary.md) |
| 0010 | 后续退役角色稿不自动套用 CC 协议 | Accepted | 2026-12-27 | [0010-future-retired-artwork-license-per-case.md](0010-future-retired-artwork-license-per-case.md) |
| 0011 | 拆分角色样貌与品牌标识许可，主宣传采用无 Logo 干净人设图 | Accepted | 2026-12-27 | [0011-character-artwork-and-brand-mark-layer-split.md](0011-character-artwork-and-brand-mark-layer-split.md) |
| 0012 | 默认公开展示面仅使用无 Logo 干净图并编号预留待补槽位 | Accepted | 2026-12-27 | [0012-clean-public-display-and-numbered-slots.md](0012-clean-public-display-and-numbered-slots.md) |
| 0013 | 补入无 Logo 主视图 V2-17 与标准证件照 V2-18 | Accepted | 2026-12-27 | [0013-supply-clean-main-view-and-id-photo.md](0013-supply-clean-main-view-and-id-photo.md) |
