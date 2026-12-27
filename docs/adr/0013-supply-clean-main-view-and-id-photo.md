# 0013: 补入无 Logo 主视图 V2-17 与标准证件照 V2-18

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** `linxira-artwork/characters/linxira/v2/IMAGE-REGISTER.md`、`linxira-artwork/characters/linxira.md`、`Linxira-OS.github.io/src/components/CharacterDossier.astro`

## Context

ADR 0012 预留了 V2-17 主视图、V2-18 标准证件照、V2-19 Live2D 主底稿三个待补槽位。用户已提供两张 864×1152 PNG：无 Logo 单张主视图与无 Logo 标准证件照，经核对均无发夹、胸牌、挂绳工牌或可识别品牌标识。

## Decision

1. 将提供的主视图登记为 **V2-17**，源文件 `characters/linxira/v2/linxira-main-clean-v2.png`；官网展示图 `public/assets/characters/linxira/linxira-main-clean-v2.webp`，用于角色档案页顶部主图与首页角色卡片。
2. 将提供的标准证件照登记为 **V2-18**，源文件 `characters/linxira/v2/linxira-id-photo-clean-v2.png`；官网展示图 `public/assets/characters/linxira/linxira-id-photo-clean-v2.webp`，用于角色档案页 `01 标准证件页` 与额外展示页。
3. 主宣传组合更新为 **V2-17 单张主视图 + V2-08 干净人设三视图**；默认公开展示面仍只使用无 Logo 干净版。
4. 待补槽位仅剩 **V2-19 Live2D 主底稿**；现有 V2-10 耳机配件透明底稿继续作为干净备用公开。
5. 同步更新 `IMAGE-REGISTER.md`、`LICENSE.md`、`characters/linxira.md`、`TRADEMARKS.md`、README 与官网角色档案页/额外展示页/首页卡片。

## Consequences

- **收益：** 角色档案页主图与标准证件页不再显示占位；干净主宣传组合完整；官网只展示无 Logo 图像的规则保持成立。
- **代价：** V2-19 Live2D 主底稿仍显示占位，待补后需再次替换与同步登记表。
- **触发条件：** 收到 V2-19 干净 Live2D 主底稿后，按登记表编号替换额外展示页占位并更新登记表。

## Alternatives

- **把 V2-17 仅放额外展示页，不动角色页顶部：** 否决。用户提供主视图的目的就是替换角色页主图槽位。
- **把显证件照继续放在公开页并靠文字标注：** 否决。违反默认公开展示面仅使用无 Logo 干净版的规则。

## Links

- [ADR 0012](0012-clean-public-display-and-numbered-slots.md)
- `linxira-artwork/characters/linxira/v2/IMAGE-REGISTER.md`
