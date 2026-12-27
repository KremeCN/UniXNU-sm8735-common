# UniXNU-sm8735-common

English | [中文](README.zh-CN.md)

Shared UniXNU Format 2 SoC support for the **Qualcomm Snapdragon 8s Gen 4** family (device-tree include, kernel configuration fragment, and XNU platform patches).

Live-hardware validation has been performed on the AP-only Wi-Fi tablet variant **`SM8735P`** (`TUNAP`, `soc_id = 694`, revision `1.1`) using the Lenovo Xiaoxin Pad Pro 13 runtime FDT; common AP peripheral addresses are expected by design to apply to `SM8735` (`TUNA`), which has not yet been tested on hardware.

## Scope and Hardware Sources

Shared register bases, MPIDR affinities, and interrupt specifiers are derived from the captured SM8735P runtime FDT (`SHA-256: 7cbc3a082bedc19450c55b966a7edb32f6abbc03225516da7ce5dce750af6b50`) and verified against live hardware drivers:

- **CPUs**: 8x ARMv9 Kryo cores (`1x Cortex-X4 + 7x Cortex-A720`) with MPIDR `Aff1` = `0..7` (`Aff0` = `0`, `Aff1:Aff0` encodings `0x000..0x700`) and PSCI 1.0 `smc` conduit.
- **Interrupt controller**: ARM GICv3 (`GICD = 0x17100000` size `0x10000`, `GICR = 0x17180000` size `0x200000` stride `0x40000`, `ITS = 0x17140000` size `0x20000`).
- **Timers**: ARMv8 architected counter at `19.2 MHz` (`0x124f800`), virtual PPI 11 (`INTID 27`) and non-secure physical PPI 14 (`INTID 30`). Boards booting iOS/iPadOS userspace may scale virtual timebase reporting to `24.0 MHz` via `timebase-hz=24000000`.
- **Shared controllers (disabled by default until enabled by a board DTS)**:
  - UFS 4.0 host `0x01d84000` + QMP v4 Niobe PHY `0x01d80000`
  - Adreno 825 (`Gen8.6.0`) `0x03d00000` + Gen8 GMU `0x03d37000` + GPU SMMU `0x03da0000`
  - SDHC2 microSD `0x08804000`
  - DWC3 USB `0x0a600000` + eUSB2 PHY `0x088e3000` + QMP USB3/DP Combo PHY `0x088e8000`
  - Iris 3.3 VPU `0x0aa00000` and MDSS / DPU 12.0.3 `0x0ae00000`
  - SPMI PMIC arbiter `0x0c42d000`, QUPv3 GENI (`0x008c0000`, `0x00ac0000`), Apps SMMUv500 `0x15000000`, and RPMh RSC `0x17a00000`

## XNU SoC Patch Series (`patches/xnu/series`)

Applied between `arch:patches/xnu/series` and `os:patches/xnu/series` on `xnu-12377.121.6`:

1. `sheng-platform-power.patch` — Platform power-manager hook point in `bsd_init.c` expected by downstream `xnu-12377` OS patches (hook naming originates from the upstream `UniXNU-sheng` reference port).
2. `gunyah-virtual-timer-only.patch` — Avoids writing `CNTP_CTL_EL0` inside `_enable_virtual_timer()` under Qualcomm Gunyah EL1 hypervisor firmware where physical timer control traps.
3. `sm8735-mpidr-aff1.patch` — Preserves `MPIDR_EL1` `Aff1:Aff0` (`#0xFFFF`) in `start.s` on non-`HAS_CLUSTER` `BCM2837` builds (`UniXNU`'s generic `ArmDTPlatform` kernel builds atop XNU's `BCM2837` board target) so all 8 `Aff1`-indexed cores boot with distinct hardware IDs.

## Usage

Pin this repository in a Format 2 device repository's `feeds.toml`:

```toml
[[source]]
name = "sm8735"
kind = "soc"
git = "https://github.com/KremeCN/UniXNU-sm8735-common.git"
commit = "<40-character-commit>"
```

Then select `soc_source = "sm8735"` in `board.toml`, include `soc:configs/sm8735.config` and `soc:patches/xnu/series` in `[kernel]`, and run from the `UniXNU` repository root:

```sh
# Replace ../UniXNU-tb376fc with your Format 2 device repository path
./unixnu fetch sm8735 -D ../UniXNU-tb376fc
./unixnu status --json -D ../UniXNU-tb376fc
```

## Devices

- [**Lenovo Xiaoxin Pad Pro 13 (`TB376FC`)**](https://github.com/KremeCN/UniXNU-tb376fc) — `SM8735P` / `TUNAP`, running iPadOS 27.0.1 (`24A446`, `arm64e`). See the device repository for per-subsystem support details.

## Legal Notice

This project is an independent open-source hardware enablement effort and is not affiliated with Apple Inc., Qualcomm Technologies, Inc., or Lenovo Group Ltd.

## License

Original device-tree, configuration, and metadata files in this repository are licensed under **BSD-2-Clause-Patent** (see [LICENSE](LICENSE)). Modifications to existing Apple Darwin XNU files under `patches/xnu/` are distributed under **APSL-2.0** (see [LICENSES/APSL-2.0.txt](LICENSES/APSL-2.0.txt)); any newly added standalone files follow their explicit `SPDX-License-Identifier` headers.
