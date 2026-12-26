# 0007: 将 Bio SDK 与知识库改为选装软件

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** [`linxira-iso-direct/target-packages.x86_64`](https://github.com/Linxira/linxira-iso-direct/blob/main/target-packages.x86_64)、[`linxira-iso-direct/build-direct-iso.sh`](https://github.com/Linxira/linxira-iso-direct/blob/main/build-direct-iso.sh)

## Context

面向下一版稳定系统的对外口径是：Linxira OS 本体为稳定基线，Bio SDK 与知识库
属于选装软件，不是必装软件。现状中：

- `linxira-bio-sdk*` 已被 `build-direct-iso.sh` 和测试禁止进入 target/candidate
  清单，仅作为 Catalog 可选条目存在，符合选装定位；
- `linxira-wiki` 仍列在 `target-packages.x86_64`、`fetch-linxira-packages.sh`
  默认集合和 `build-direct-iso.sh` 必装参数中；
- `linxira-knowledge-base` 本来就不在任何 ISO 清单中。

## Decision

1. 从 `target-packages.x86_64`、默认 fetch 集合以及 ISO 构建参数/校验中移除
   `linxira-wiki`；它不再随默认安装进入目标系统或离线闭包。
2. 保持 `linxira-bio-sdk*` 禁止进入默认 target/candidate 清单；它继续作为 Catalog
   中的可选条目，由用户通过官方包仓库按需安装。
3. `linxira-knowledge-base` 不打包进 ISO。
4. 可选软件的包定义与官方仓库发布保持不变；知识库相关仓库本身不因本决策改动。

## Consequences

- **收益：** 默认镜像更精简；稳定版对外定位清晰，知识库与 SDK 不占用必装范围。
- **代价：** 首次启动离线系统不含 wiki/SDK；需要联网后从官方仓库或 Package Center
  选装。`linxira-wiki` 若要在 Package Center 中可选，后续需在 catalog 增加条目。
- **验证：** 镜像清单/构建测试改为断言 `linxira-wiki` 不在默认基线，且
  `linxira-bio-sdk` 继续被禁止。

## Alternatives

- **保留 wiki 为必装：** 否决。与“SDK、知识库为选装”的发布口径冲突。
- **将 wiki 与 SDK 放进离线候选清单：** 本次不采用。会增大离线仓库并模糊默认与
  选装边界；后续如有离线选装需求再单独评估。
- **删除知识库仓库或包：** 否决。选装意味着仍可安装，不是下架。

## Links

- [`linxira-iso-direct/README.md`](https://github.com/Linxira/linxira-iso-direct/blob/main/README.md)
- [`linxira-catalog`](https://github.com/Linxira/linxira-catalog)（`linxira-bio-sdk` 可选条目）
