# 0011: 拆分角色样貌与品牌标识许可，主宣传采用无 Logo 干净人设图

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** [`linxira-artwork/characters/linxira/LICENSE.md`](https://github.com/Linxira/linxira-artwork/blob/master/characters/linxira/LICENSE.md)、[`linxira-artwork/TRADEMARKS.md`](https://github.com/Linxira/linxira-artwork/blob/master/TRADEMARKS.md)、`linxira-artwork/characters/linxira.md`、`Linxira-OS.github.io/src/components/CharacterDossier.astro`

## Context

当前 V2 角色美术的“自有协议”此前分散在 `TRADEMARKS.md`、`characters/linxira.md` 与网站使用政策中：
角色样貌/图像、Linxira/Origin Frame/Zeta 等品牌标识以及官方系统品牌资产没有清晰的层间边界；
“允许非商业同人”“需书面许可”的表述类似 CC BY-NC-SA 4.0 但没有明确商业边界与平台常规收益口径。
同时，V2 主图与部分扩展图实际仍保留发夹、胸牌或挂绳工牌，不能统一称为“干净版”。

用户决定：

- 角色样貌与品牌标识/产品标识拆分管理；Logo 出现在哪里很难统一界定，不要求样貌图必须出现 Logo；
- 不带 Logo 的干净人设图作为主宣传、主力宣传点；
- 自有协议作为项目私有协议打磨，精神上类似 CC BY-NC-SA 4.0 但不完全等同。

## Decision

1. 新增项目私有协议 `characters/linxira/LICENSE.md`，适用于当前 V2 角色美术（`characters/linxira/v2/` 及官网镜像），
   明确其为非 CC 的项目自定义协议，并拆分资产层：
   - Layer A 角色样貌与官方角色图像：本政策；
   - Layer B 品牌标识/产品标识：`TRADEMARKS.md`，不随角色美术许可授予；
   - Layer C 官方随附分发资产：README/TRADEMARKS 有限分发；
   - Layer D 退役稿：V1 按 CC BY-NC-SA 4.0，未来逐案（ADR 0010）；
   - Layer E 第三方资产：各自许可。
2. 主宣传/主力人设图确定为不带 Logo 的干净三视图 `characters/linxira/v2/extras/linxira-turnaround-longhair-v2.jpg`；
   官网角色档案页与首页角色卡片优先使用该图，Logo/产品标识作为独立版面层按需叠加。
3. 发夹/胸牌/挂绳工牌/挂件属于可选服装细节；是否出现不影响角色样貌许可；Logo 出现位置不作为角色样貌许可条件，
   实际使用官方 Logo 仍按 `TRADEMARKS.md`。
4. 角色样貌许可允许个人非商业同人创作、引用、非商业改编与分享；平台常规创作激励/流量分成收益不视为禁止的商业化使用，
   但不构成商业授权；商品销售、付费内容、广告/联名/带货、付费约稿、众筹、商业 AI 训练及其他直接或间接获利需书面许可。
5. 逐图核对 V2 主图与扩展图的发夹/胸牌/工牌情况并写入 `characters/linxira.md`；官网额外展示页按实际画面逐图标注，
   不再把含标识的图统称为干净版。

## Consequences

- **收益：** 许可层级清晰；角色样貌与品牌标识解耦；主宣传有唯一无 Logo 干净人设图；社区个人非商业二创与平台常态收益口径明确；
  V2 图像标识现状有可维护的逐图对照表。
- **代价：** 角色美术许可、TRADEMARKS、角色简报与官网页面需同步维护；在正式视觉定稿前，发夹/胸牌/工牌仍可能出现于部分图像，
  需要持续按表更新标注。
- **触发条件：** 新增 V2 图像、替换主宣传图、未来退役 V2 或修改品牌标识政策时，需同步更新 LICENSE.md、逐图核对表与官网标注。

## Alternatives

- **继续把角色美术与品牌标识放在同一“自有协议”下：** 否决。Logo 使用范围与角色样貌许可相互缠绕，难以界定和授权。
- **强制所有样貌图都不出现 Logo 才给许可：** 否决。Logo 位置难以统一界定，且现有 V2 图像仍有部分保留标识。
- **直接把 V2 角色美术套用 CC BY-NC-SA 4.0：** 否决。正式稿需要保留品牌控制、商业许可与主宣传图策略，CC 不可撤回且不能覆盖商标/品牌层。

## Links

- [`characters/linxira/LICENSE.md`](https://github.com/Linxira/linxira-artwork/blob/master/characters/linxira/LICENSE.md)
- [`characters/linxira.md`](https://github.com/Linxira/linxira-artwork/blob/master/characters/linxira.md)
- [`TRADEMARKS.md`](https://github.com/Linxira/linxira-artwork/blob/master/TRADEMARKS.md)
- [ADR 0010](0010-future-retired-artwork-license-per-case.md)
