# 0012: 默认公开展示面仅使用无 Logo 干净图并编号预留待补槽位

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** `linxira-artwork/characters/linxira/v2/IMAGE-REGISTER.md`、`linxira-artwork/characters/linxira/LICENSE.md`、`Linxira-OS.github.io/src/components/CharacterDossier.astro`、`CharacterExtras.astro`

## Context

ADR 0011 已拆分角色样貌与品牌标识并确定干净人设图为主宣传，但官网仍展示部分带发夹/胸牌/挂绳工牌的 V2 图像（包括 hero、证件照、场景图、额外展示主视觉等）。用户要求：

- 默认公开展示面全部换成不带 Logo 的干净版本；
- 先对图片编号，后续会补入无 Logo 主视图、无 Logo Live2D 透明底稿、无 Logo 标准证件照；
- 不能把带标识的旧图继续作为默认展示图。

## Decision

1. **默认公开仅干净版**：官网首页卡片、角色档案页、额外展示页、品牌资产文档只展示无 Logo/发夹/胸牌/挂绳工牌的干净图；带标识的 V2 原图保留在美术源仓，不进入官网 `public/` 目录与公开页面。
2. **图片编号登记**：新增 `characters/linxira/v2/IMAGE-REGISTER.md`，V2-01～V2-16 覆盖现有图像并记录标识检查、公开状态；官网相关资源同步为公开镜像。
3. **待补槽位编号保留**：
   - **V2-17** 主视图（单张无 Logo 主视觉）：角色档案页顶部 hero 槽位，当前显示占位；到位后替换，当前主宣传由 V2-08 干净人设图承担；
   - **V2-18** 无 Logo 标准证件照：角色档案页 `01 标准证件页` 槽位，当前显示占位；
   - **V2-19** 无 Logo Live2D 主底稿：额外展示页 Live2D 槽位，当前显示占位；已有 V2-10 耳机配件干净透明底稿继续作为公开备用。
4. **公开页面重组**：
   - 角色档案页：hero 与证件照用占位槽；概念与场景区改用干净场景 V2-13～V2-16；三视图改用干净 Q版三视图 V2-09；主宣传区保留 V2-08；
   - 额外展示页：只展示 V2-08、V2-09、V2-10、V2-13～V2-16，并为 V2-17/V2-18/V2-19 显示编号占位；
   - 官网 `public/assets/characters/linxira/` 移除带标识 V2 文件（源文件仍在 artwork 仓）。
5. 后续补图时按编号替换槽位并更新登记表与页面；V1 废稿存档仍按其独立 CC BY-NC-SA 4.0 页面处理。

## Consequences

- **收益：** 公开展示面不再依赖人工判断哪些图带标识；后续补图有明确编号与落位；带标识源图不泄露到公开页面。
- **代价：** 在 V2-17/18/19 到位前，角色档案页 hero 与证件照、额外展示 Live2D 主槽位显示占位而非成品图；可用的干净场景/三视图仍正常展示。
- **触发条件：** 新图入库或替换 V2-17/18/19 时，先核对无 Logo 再替换，并更新登记表与所有公开页面。

## Alternatives

- **继续保留带标识原图并加注说明：** 否决。用户明确要求默认公开展示面全部换成无 Logo 版本。
- **把发夹/胸牌 P 掉或裁切后直接使用：** 否决。属于修改原图且效果不可控，等用户补干净版本；当前仅用现成干净图与编号占位。
- **所有非干净槽位都空置：** 否决。已有干净长狼尾/Q版三视图、四张场景与耳机透明底稿可正常公开展示。

## Links

- `linxira-artwork/characters/linxira/v2/IMAGE-REGISTER.md`
- `linxira-artwork/characters/linxira/LICENSE.md`
- [ADR 0011](0011-character-artwork-and-brand-mark-layer-split.md)
