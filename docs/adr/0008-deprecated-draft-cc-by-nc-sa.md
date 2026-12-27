# 0008: 废弃稿件采用 CC BY-NC-SA 4.0，正式稿件保留自有协议

- **Status:** Superseded by 0010
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** [`linxira-artwork/characters/linxira.md`](https://github.com/Linxira/linxira-artwork/blob/master/characters/linxira.md)、[`linxira-artwork/TRADEMARKS.md`](https://github.com/Linxira/linxira-artwork/blob/master/TRADEMARKS.md)、`linxira-artwork/characters/linxira/archive/v1-deprecated/LICENSE.txt`

## Context

林曦冉 V1 角色图（青绿双马尾初稿）已被 V2（蜜桃杏狼尾长发、奶白/深墨服装）取代，
不再作为正式形象。用户明确区分两类稿件：

- 废弃稿件：统一使用 **CC BY-NC-SA 4.0**，允许社区非商业引用与改编；
- 正式使用稿件：继续遵循 Linxira 自有协议（保留权利 + `TRADEMARKS.md`）。

项目原有品牌资产默认保留全部权利；需要明确废稿的许可例外及商标排除，避免与正式稿
政策冲突。

## Decision

1. 凡是项目正式标记并归档为废弃的稿件（deprecated drafts），统一采用
   **CC BY-NC-SA 4.0** 许可，并在归档目录附 `LICENSE.txt` 说明署名、来源与范围。
2. 当前及后续正式使用稿件不适用 CC 协议，继续遵循 `TRADEMARKS.md` 与中国
   `characters/linxira.md` 的 Linxira 自有协议。
3. CC 许可仅覆盖项目可主张的插画/设计著作权，不包含 Linxira、Linxira OS、
   Origin Frame、Zeta、Zeta LZ、林曦冉等名称、Logo 与商标；不得暗示官方背书。
4. CC 授权公开发布后不可撤销；只有永久退出正式使用的稿件才标记为废稿，不能把
   可能回收的过渡版本按废稿发布。
5. 首个适用对象为 V1 角色图存档：
   `linxira-artwork/characters/linxira/archive/v1-deprecated/` 与官网
   `/zh/characters/linxira/archive/v1/`、`/en/characters/linxira/archive/v1/`。

## Consequences

- **收益：** 废稿许可公开透明，社区可以按统一协议进行非商业二次创作；正式稿与
  品牌商标保持独立保护。
- **代价：** 废稿一旦发布 CC 许可即不可撤销，项目不能收回该版本的 CC 授权；
  归档时必须保留来源、署名与商标排除说明；正式稿与废稿需分目录、分页面展示。
- **风险控制：** 仅对确认永久弃用的稿件应用 CC 许可；生成模型输出可能涉及
  著作权不确定性，许可说明只覆盖项目可主张的权利。

## Alternatives

- **所有角色图统一 CC BY-NC-SA 4.0：** 否决。正式稿需要保留项目自有协议与
  商标控制，不进入 CC 体系。
- **废稿也保留全部权利：** 否决。用户希望废弃稿件可被社区非商业使用与再创作。
- **废稿使用 CC BY 4.0（允许商业）：** 否决。与品牌资产的商用控制及非商业同人
  政策不一致。

## Links

- [`linxira-artwork/TRADEMARKS.md`](https://github.com/Linxira/linxira-artwork/blob/master/TRADEMARKS.md)
- [`linxira-artwork/characters/linxira.md`](https://github.com/Linxira/linxira-artwork/blob/master/characters/linxira.md)
- [CC BY-NC-SA 4.0 legal code](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode)
