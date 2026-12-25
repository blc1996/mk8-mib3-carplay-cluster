# 大众 Golf Mk8 MIB3 (MOI3) CarPlay 仪表盘投屏导航 & 自动启停默认关闭

> **语言:** [English](README.md) | 简体中文

> **源码、预编译二进制与完整教程在哪里？**  
> **[前往 `blc1996/mib3-carplay-cluster` ->](https://github.com/blc1996/mib3-carplay-cluster)**  
> 由于 GitHub 全局搜索不会索引 fork 仓库，本仓库作为可搜索的入口页面，直接指向包含全部源码、预编译 `aarch64` 二进制、中英文文档及实车安装照片的活跃 fork。

在搭载 **MIB3（LG / MOI3）** 车机的 **大众 Golf Mk8（MQB Evo、GTI / R）** 上，将 **Apple CarPlay 苹果地图** 实时投屏至 **Digital Cockpit Pro 全液晶仪表盘**，并提供可选的纯 RAM **自动启停默认关闭（Auto Start-Stop Off）** 模块 — 支持 **2024+ SFD2 锁定**、**无 GEM 工程菜单权限** 的车辆。

| 夜间双屏效果 | 仪表盘近景 |
| :---: | :---: |
| ![VW Golf Mk8 夜间双屏 Apple CarPlay 效果](https://raw.githubusercontent.com/blc1996/mib3-carplay-cluster/main/docs/images/golf8-dual-screen-night.jpg) | ![VW Golf Mk8 Digital Cockpit Pro CarPlay 苹果地图](https://raw.githubusercontent.com/blc1996/mib3-carplay-cluster/main/docs/images/golf8-cluster-night.jpg) |

## 项目简介

本项目基于 [`aslaniar/mib3-carplay-cluster`](https://github.com/aslaniar/mib3-carplay-cluster)，新增完整的 **大众 Golf Mk8 / MQB Evo** 适配，并结合 [`bolo9823/MIB3-LG-Toolbox`](https://github.com/bolo9823/MIB3-LG-Toolbox) 实现可选的开机持久化启动。CarPlay 与原厂导航协议栈在磁盘上零修改 — shim、推流器与守护进程全部运行在 RAM（`/tmp` 与 `/dev/shm`）中。

## 实车测试环境

| 项目 | 信息 |
| --- | --- |
| 车型 | 2024 美规大众 Golf Mk8 GTI SE（MQB Evo、SFD2 锁定、无 GEM） |
| 车机平台 | MIB3（LG / MOI3） |
| 设备零件号 | `5H0035877D` |
| 硬件 / 软件版本 | HW `H67` / SW `1990` |
| 控制单元版本 | HW `H49` / SW `2103` |
| 导航数据库 | `22.12` |

## 核心特性与 Golf Mk8 改进

- **Golf Mk8 / MQB Evo 网络适配**：自动探测 `eth0.3`（VLAN 3）与 RSI 推流端点，设置 `SO_PRIORITY=3`（802.1Q PCP 3）与 **`IPV6_MULTICAST_HOPS=255`**（MQB Evo 网关组播转发必需），1 kHz 单调毫秒 RTP 时间戳，每个 IDR 附带 PAT+PMT+PCR，稳定 **30 fps** 输出（`drop=0`）。
- **动态 `AirPlayReceiverSession` 偏移发现**：启动时扫描 AArch64 指令动态捕获 `pairVerifySession` 与 `aesKey` 结构体偏移，不再依赖 `MU0883` 硬编码偏移。
- **免 GEM / 免 SFD2 的纯 RAM 持久化启动**：通过 `prework_btapp.sh` + `cluster_manager.py` 启动，内置安全模式熔断器，并支持在任意 FAT32 U 盘放置 **`mib3shim.disable`** 反向开关随时停用。
- **可选自动启停默认关闭**：按需启用的纯 RAM Java 8 代理（`startstop_off.jar`），每个点火周期自动关闭一次启停功能，无需解锁 SFD2 或修改磁盘 `.jar`（默认关闭，仅在显式复制至 U 盘后生效）。
- **安全区调优与仪表始终深色模式**：`VA2 = 416,56,448,336` 在全局视图下完整避开左右双圆盘与上下栏并保持 `classification=2`；`MIB3_SHIM_NIGHT=1` 独立将仪表地图设为深色，不影响中控屏日夜切换。
- **可选方向盘语音键（PTT）短按切驾驶模式**：按需启用的纯 RAM Java 8 代理（`ptt_mode.jar`），短按屏蔽原厂语音并循环切换驾驶模式（`Comfort → Sport → Custom → Eco → Comfort`），保留长按呼出 Siri。

## 文档导航（位于 `blc1996/mib3-carplay-cluster`）

| 文档 | English | 简体中文 |
| --- | --- | --- |
| 主仓库与总览 | [README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/README.md) | [README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/README.zh-CN.md) |
| Golf Mk8 技术指南与安装截图 | [docs/golf-mk8-guide.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/golf-mk8-guide.md) | [docs/golf-mk8-guide.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/golf-mk8-guide.zh-CN.md) |
| 原理解析（架构与注入流程） | [docs/how-it-works.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/how-it-works.md) | [docs/how-it-works.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/how-it-works.zh-CN.md) |
| 可选自动启停默认关闭模块 | [contrib/startstop-off/README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/startstop-off/README.md) | [contrib/startstop-off/README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/startstop-off/README.zh-CN.md) |
| 可选语音键短按切驾驶模式模块 | [contrib/ptt-mode/README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/ptt-mode/README.md) | [contrib/ptt-mode/README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/ptt-mode/README.zh-CN.md) |
| Mod Center 集成脚本 | [contrib/mib3-lg-toolbox/README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/mib3-lg-toolbox/README.md) | [contrib/mib3-lg-toolbox/README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/mib3-lg-toolbox/README.zh-CN.md) |

## 关键词

大众高尔夫 8 · VW Golf Mk8 · MQB Evo · GTI · Golf R · MIB3 LG · MOI3 · Digital Cockpit Pro · Apple CarPlay · 苹果地图 · 仪表盘投屏 · 始终深色 · Always Dark · SFD2 · 免 GEM · `5H0035877D` · SW `1990` · 自动启停默认关闭 · Auto Start-Stop Off · 驾驶模式 · Driving Mode · PTT · 语音键

## 致谢

- **[aslaniar/mib3-carplay-cluster](https://github.com/aslaniar/mib3-carplay-cluster)** — 上游 CarPlay 仪表盘投屏项目。
- **[bolo9823/MIB3-LG-Toolbox](https://github.com/bolo9823/MIB3-LG-Toolbox)** — MIT 许可的 Mod Center 基础框架。

本仓库及所链接的 fork 均不包含或分发任何 LG、大众或 Apple 的专有固件、二进制文件或 SWDL 升级包。

## 免责声明与许可证

**风险自负，谨慎安装。** 本软件按**现状（AS IS）**提供，不附带任何明示或暗示的担保。程序需要 root 权限，会通过 `ptrace` 向运行中的 `carplay` 进程注入代码，并在配合 `contrib/mib3-lg-toolbox/` 使用时向车机安装启动钩子。使用者须自行承担车机稳定性、车辆质保、法律法规合规及驾驶安全等全部责任。

所链接的 fork 采用 **GPL-3.0-or-later** 许可证；`contrib/mib3-lg-toolbox/` 下的集成脚本保留上游的 **MIT License**。
