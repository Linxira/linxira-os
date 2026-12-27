# 0010: 后续退役角色稿不自动套用 CC 协议

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** [ADR 0008](0008-deprecated-draft-cc-by-nc-sa.md)、[ADR 0009](0009-cc-by-nc-sa-commercial-use-boundary.md)、`linxira-artwork/characters/linxira/archive/v1-deprecated/LICENSE.txt`、`linxira-artwork/TRADEMARKS.md`

## Context

用户确认：V1 版本已不再使用，因此 V1 废稿采用 CC BY-NC-SA 4.0 没有问题；
但若未来 V2 也被淘汰且形象改动较大，不一定要继续使用 CC 协议，可以换用其他
协议或保留项目自有权利。CC 4.0 是公开、不可撤回的著作权许可，未必适合所有
退役形象，尤其当旧形象可能仍与品牌识别相关时。

ADR 0008 的「废弃稿件统一采用 CC BY-NC-SA 4.0」与 ADR 0009 的宽泛表述需要
收窄为仅适用于 V1 及项目明确决定采用 CC 的退役稿。

## Decision

1. **V1 保持不变**：V1 废稿继续使用 **CC BY-NC-SA 4.0**，并保留 ADR 0009
   的商业使用认定、平台常规收益说明与商标排除；已发布许可不可撤回。
2. **后续退役稿逐案决定**：未来退役的角色稿（包括 V2 若被淘汰）不自动套用
   CC 协议。项目须在退役归档时单独确定许可，并写入该归档的 `LICENSE.txt`；
   在那之前默认保留全部权利。
3. **V2 及当前正式稿**继续遵循项目自有协议与 `TRADEMARKS.md`，不进入 CC 体系。
4. **后续可选方案**（不再预先限定为 CC BY-NC-SA）：
   - 保留全部权利 + 单独的 Linxira 非商业同人政策/自定义退役形象许可；
   - 若希望标准化公开授权且允许非商业改编：CC BY-NC-SA 4.0；
   - 若希望标准化公开授权但禁止分发改编：CC BY-NC-ND 4.0（注意这会禁止
     分享改图、Live2D 拆分等衍生作品）；
   - 只有在明确放弃旧形象的非商业控制时才考虑 CC BY/CC0，目前不推荐。
5. **默认倾向**：若退役形象与当前品牌差异较大、仍承载旧品牌识别，优先采用
   项目自有协议（保留权利 + 非商业同人政策），而不是 CC；若旧形象已与品牌
   脱钩且希望社区自由非商业二创，再考虑 CC BY-NC-SA 4.0。

## Consequences

- **收益：** V1 的社区许可继续有效；未来退役稿可按品牌与社区目标逐案选择
  更可控的许可，不会被「统一 CC」提前锁死；避免误以为所有废稿都会自动进入
  CC 体系。
- **代价：** 每次退役都要单独决策并写 `LICENSE.txt`；需要维护项目自有退役
  形象许可/政策模板；若未来选择 CC，仍需承担不可撤回与 NC 边界解释成本。
- **触发条件：** 当 V2 或其他正式形象准备永久退役时，先决定是否继续使用
  CC、改用自定义协议或保留全部权利，再归档与上线。

## Alternatives

- **所有退役稿一律 CC BY-NC-SA 4.0：** 否决（取代 ADR 0008 的宽泛规则）。
  形象改动较大或品牌仍有关联时，项目需要保留更灵活的许可选择。
- **所有退役稿一律保留全部权利：** 否决。V1 已确认适合 CC，且社区非商业
  二创对旧稿有正向价值；但不强制未来都这样。
- **V2 退役时直接用 CC BY-NC-ND 4.0：** 暂不预设。ND 可防止分发改编，但
  也会阻止 Live2D 拆分与改图分享；应根据当时是否需要社区二创再决定。

## Links

- [CC BY-NC-SA 4.0 deed](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- [CC BY-NC-ND 4.0 deed](https://creativecommons.org/licenses/by-nc-nd/4.0/)
- [ADR 0008](0008-deprecated-draft-cc-by-nc-sa.md)
- [ADR 0009](0009-cc-by-nc-sa-commercial-use-boundary.md)
