# UniXNU-sm8735-common

[English](README.md) | 中文

本仓库为 **UniXNU Format 2** 提供高通骁龙 8s Gen 4 系列的共享 SoC 支持，包含公共设备树（DTSI）、内核配置片段及 XNU 平台补丁。

当前实机验证在无基带 Wi-Fi 平板变体 **`SM8735P`（`TUNAP`，`soc_id = 694`，revision `1.1`）** 上完成，寄存器与中断参数提取自联想小新 Pad Pro 13 的运行时设备树；AP 公共外设基址按设计预期同样适用于 `SM8735`（`TUNA`），但尚未在 `SM8735` 设备上验证。

## 覆盖范围与硬件依据

共享寄存器基址、MPIDR 亲和性及中断说明符提取自实机运行时 FDT（`SHA-256: 7cbc3a082bedc19450c55b966a7edb32f6abbc03225516da7ce5dce750af6b50`），并经驱动验证：

- **CPU**：8 核 ARMv9 Kryo 集群（`1× Cortex-X4 + 7× Cortex-A720`），各核心的 MPIDR `Aff1` 字段为 `0..7`、`Aff0` 均为 `0`（对应的 `Aff1:Aff0` 编码为 `0x000..0x700`），通过 PSCI 1.0 `smc` 接口管理核心电源状态。
- **中断控制器**：ARM GICv3（`GICD = 0x17100000` 大小 `0x10000`，`GICR = 0x17180000` 大小 `0x200000` 步长 `0x40000`，`ITS = 0x17140000` 大小 `0x20000`）。
- **定时器**：ARMv8 架构计数器物理频率 `19.2 MHz`（`0x124f800`），虚拟定时器 PPI 11（`INTID 27`）、非安全物理定时器 PPI 14（`INTID 30`）。运行 iOS/iPadOS 用户态的设备可通过 `timebase-hz=24000000` 将虚拟时基上报缩放为 `24.0 MHz`。
- **共享外设控制器（默认 `disabled`，由具体板级 DTS 按需启用）**：
  - UFS 4.0 主控制器 `0x01d84000` + QMP v4 Niobe PHY `0x01d80000`
  - Adreno 825（`Gen8.6.0`）`0x03d00000` + Gen8 GMU `0x03d37000` + GPU SMMU `0x03da0000`
  - SDHC2 microSD `0x08804000`
  - DWC3 USB `0x0a600000` + eUSB2 PHY `0x088e3000` + QMP USB3/DP Combo PHY `0x088e8000`
  - Iris 3.3 VPU `0x0aa00000` 与 MDSS / DPU 12.0.3 `0x0ae00000`
  - SPMI PMIC 仲裁器 `0x0c42d000`、QUPv3 GENI（`0x008c0000`、`0x00ac0000`）、Apps SMMUv500 `0x15000000` 及 RPMh RSC `0x17a00000`

## XNU SoC 补丁序列（`patches/xnu/series`）

以下补丁适用于 `xnu-12377.121.6`，按顺序在架构层（`arch:patches/xnu/series`）补丁之后、操作系统层（`os:patches/xnu/series`）补丁之前应用：

1. `sheng-platform-power.patch` —— 在 `bsd_init.c` 中提供下游 `xnu-12377` OS 补丁所需的平台电源管理钩子点（钩子与文件命名沿袭自上游参考机型 `UniXNU-sheng`）。
2. `gunyah-virtual-timer-only.patch` —— 在高通 Gunyah EL1 hypervisor 固件环境下避免在 `_enable_virtual_timer()` 内写物理定时器控制寄存器 `CNTP_CTL_EL0` 触发异常陷入。
3. `sm8735-mpidr-aff1.patch` —— 在未开启 `HAS_CLUSTER` 的 `BCM2837` 构建目标上（`UniXNU` 的 `ArmDTPlatform` 通用设备树内核复用 XNU 的 `BCM2837` 板级构建目标）于 `start.s` 保留 `MPIDR_EL1` 的 `Aff1:Aff0` 位（`#0xFFFF`），使按 `Aff1` 编号的全部 8 颗核心以独立硬件 ID 启动。

## 使用方法

在 Format 2 设备仓库的 `feeds.toml` 中固定本仓库版本：

```toml
[[source]]
name = "sm8735"
kind = "soc"
git = "https://github.com/KremeCN/UniXNU-sm8735-common.git"
commit = "<40-character-commit>"
```

随后在设备仓库的 `board.toml` 中声明 `soc_source = "sm8735"`，在 `[kernel]` 中引入 `soc:configs/sm8735.config` 与 `soc:patches/xnu/series`，并在 `UniXNU` 仓库根目录执行：

```sh
# 其他设备请将 ../UniXNU-tb376fc 替换为对应设备仓库路径
./unixnu fetch sm8735 -D ../UniXNU-tb376fc
./unixnu status --json -D ../UniXNU-tb376fc
```

## 已接入设备

- [**联想小新 Pad Pro 13（`TB376FC`）**](https://github.com/KremeCN/UniXNU-tb376fc) —— `SM8735P` / `TUNAP`，适配 iPadOS 27.0.1（`24A446`，`arm64e`）。各子系统支持情况详见设备仓库。

## 法律声明

本项目为独立的开源硬件适配项目，与 Apple Inc.、Qualcomm Technologies, Inc. 及联想集团（Lenovo Group Ltd.）无任何关联。

## 许可证

本仓库原创设备树、配置及元数据文件按 **BSD-2-Clause-Patent** 许可证授权（详见 [LICENSE](LICENSE)）。`patches/xnu/` 下针对既有 Apple Darwin XNU 文件的修改按 **APSL-2.0** 分发（见 [LICENSES/APSL-2.0.txt](LICENSES/APSL-2.0.txt)）；补丁中新增的独立文件遵循其文件头显式声明的 `SPDX-License-Identifier`。
