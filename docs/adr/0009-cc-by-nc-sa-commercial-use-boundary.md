# 0009: 明确 CC BY-NC-SA 4.0 废稿许可的商业使用边界

- **Status:** Superseded by 0010
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** [ADR 0008](0008-deprecated-draft-cc-by-nc-sa.md)、`linxira-artwork/characters/linxira/archive/v1-deprecated/LICENSE.txt`、`Linxira-OS.github.io/src/components/CharacterArchiveV1.astro`

## Context

ADR 0008 确定废弃稿件统一采用 CC BY-NC-SA 4.0，但 CC 的 NonCommercial 条款
没有逐项列出平台创作激励、流量分成等场景。用户要求补充明确的商业使用认定，
避免社区个人二创的平台常规收益被误判，同时保留对商品销售、广告、品牌联名等
商业行为的控制。

另外评估过是否改用 CC BY-NC-ND 4.0：ND（NoDerivatives）只允许分享未修改的
原作，不允许分发改编；与允许社区非商业改编、Live2D 拆分与二创的目标冲突。

## Decision

1. 废弃稿件继续使用 **CC BY-NC-SA 4.0**（署名—非商业—相同方式共享 4.0 国际），
   不改用 CC BY-NC-ND 4.0。
2. 在各废稿归档 `LICENSE.txt`、官网 V1 归档页、`characters/linxira.md` 与
   `TRADEMARKS.md` 中同步补充商业使用认定：
   - 项目从未授予任何官方或非官方商业授权；
   - 普通创作者个人非商业二创参与平台常规创作激励、个人激励、流量分成等获得的
     平台常规收益，不视为本说明禁止的商业化使用，但不构成商业授权；
   - 商品/周边/数字商品销售、付费墙/会员/订阅/付费内容、广告投放/品牌赞助/联名/
     带货/返佣、商业产品标识或宣传、众筹及其他直接或间接获利行为，须事先取得
     书面许可；
   - 非商业分享与改编须署名、注明许可与是否修改，并以相同许可分发，不得暗示
     官方背书；
   - 侵权或商业化使用应立即停止；项目保留追究法律责任与解释本说明的权利。
3. 该补充说明是对 CC 许可 NonCommercial 条件的项目解释与额外许可，不替换 CC
   许可文本；冲突时以 CC BY-NC-SA 4.0 许可文本为准。
4. 正式使用稿件与品牌标识仍不适用 CC 许可，继续遵循 `TRADEMARKS.md`。

## Consequences

- **收益：** 社区个人非商业二创的平台常规收益有明确口径；商业使用边界与维权
  立场公开可引用；SA 保留二次创作与 Live2D 拆分的自由。
- **代价：** 许可说明变长，需在 LICENSE、官网归档页与角色简报多处同步；平台
  常规收益与商业变现的边界仍需按个案判断。
- **触发条件：** 若未来需要禁止衍生作品分发，可对新的特定资产改用
  CC BY-NC-ND 4.0 或保留全部权利，但已发布的 CC BY-NC-SA 4.0 授权不可撤销。

## Alternatives

- **改用 CC BY-NC-ND 4.0：** 否决。ND 不允许分发改编作品，与创建非商业二创、
  Live2D 拆分素材的目标冲突；且 SA 已满足非商业控制与改编回馈要求。
- **仅保留 CC 许可原文，不补充说明：** 否决。平台激励、流量分成与商业化的
  边界不够清晰，社区创作者和潜在侵权方都缺少可执行口径。
- **采用 CC BY-NC 4.0（无 SA/ND）：** 否决。允许改编但不要求相同方式共享，
  会失去对改编作品沿用非商业许可的约束。

## Links

- [CC BY-NC-SA 4.0 deed](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- [CC BY-NC-ND 4.0 deed](https://creativecommons.org/licenses/by-nc-nd/4.0/)
- [ADR 0008](0008-deprecated-draft-cc-by-nc-sa.md)
