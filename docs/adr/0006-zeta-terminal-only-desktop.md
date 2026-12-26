# 0006: 桌面只预装 Zeta Terminal，Agent/IDE 由 Terminal 管理

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** 用户（所有者）
- **Links:** [`linxira-iso-direct/desktop-packages.x86_64`](https://github.com/Linxira/linxira-iso-direct/blob/main/desktop-packages.x86_64)、[`linxira-iso-direct/build-direct-iso.sh`](https://github.com/Linxira/linxira-iso-direct/blob/main/build-direct-iso.sh)、`packages/packages/linxira-zeta-terminal/`、[`0005-node-npm-bun-baseline.md`](0005-node-npm-bun-baseline.md)

## Context

V1 桌面 ISO 通过 `[linxira-zeta]` 仓库预装 `linxira-zeta` meta 包以及
`linxira-zeta-c-bin`、`linxira-zeta-ide` 两个 payload，构建脚本强制校验这三个
artifact；Agent/IDE 也作为离线仓库内容随镜像分发。

现在 Zeta Terminal 自带管理工具，可在首次启动后安装和管理 Zeta Agent
（`zetacode`）与 Zeta IDE，支持 npm 版本或二进制版本，并可跟随 GitHub 更新。
Terminal 欢迎页面会明确提示使用 AI 需要网络；Terminal 自身继续通过
`[linxira-zeta]` pacman 仓库更新。Zeta 侧只需要发布 Terminal，不再需要 meta
协调包。

## Decision

1. 桌面附加清单 `desktop-packages.x86_64` 只包含 `linxira-zeta-terminal`；仅当
   Catalog 桌面选择为 `desktop-plasma` 或 `desktop-cosmic` 时追加，服务器和最小
   安装不安装。
2. ISO 的 fetch 默认集合、离线仓库和构建参数只接收 `linxira-zeta-terminal`；
   `build-direct-iso.sh` 不再接收或校验 `linxira-zeta`、`linxira-zeta-c-bin`、
   `linxira-zeta-ide`，改为校验 Terminal 包本身（`zeta-terminal`、`zetacode`、
   desktop 文件、图标与许可证）。
3. Calamares 桌面校验只要求 `linxira-zeta-terminal`；目标系统在安装 Terminal 后
   仍登记 `[linxira-zeta]` 仓库以便 pacman 更新 Terminal。
4. `zetacode` 与 `zetaide` 不再作为 ISO 预装 pacman 包或离线闭环的一部分；由
   Terminal 内部管理工具在首次启动后安装/更新，需要联网。
5. ISO 签名、包签名与发布门要求不变。

## Consequences

- **收益：** 去掉约 200 MiB 以上的 Agent/IDE 离线 payload；ISO 包清单、构建校验、
  测试和 Zeta 发布边界统一收敛到 Terminal 单包；Agent/IDE 可独立演进。
- **代价：** 首次启动的离线系统只有 Terminal，没有 Agent/IDE；用户需要联网后由
  Terminal 安装，欢迎页与文档必须说明这一点。旧 `linxira-zeta` meta/`c-bin`/`ide`
  包定义在 `packages` 仓中可继续保留但不再进入 ISO；后续是否清理另行决定。
- **验证：** `linxira-iso-direct` 的包清单测试、Calamares 校验测试与构建校验测试
  需与 Terminal 单包策略一致。

## Alternatives

- **保留 meta + 两个 payload 三包套件：** 否决。与 Terminal 自管理 Agent/IDE 的
  新边界冲突，增加离线体积与构建耦合。
- **Zeta 完全不入 ISO，由用户手动安装：** 否决。桌面稳定版需要预装 Terminal 作为
  Zeta 产品入口。
- **同时预装 Agent/IDE 并允许 Terminal 覆盖：** 否决。会形成双份安装来源和版本
  漂移，违背只发布 Terminal 的决定。

## Links

- [`linxira-iso-direct/desktop-packages.x86_64`](https://github.com/Linxira/linxira-iso-direct/blob/main/desktop-packages.x86_64)
- [`linxira-iso-direct/README.md`](https://github.com/Linxira/linxira-iso-direct/blob/main/README.md)
- [`packages/packages/linxira-zeta-terminal/PKGBUILD`](https://github.com/Linxira/packages/blob/main/packages/linxira-zeta-terminal/PKGBUILD)
