# SM8735 / SM8735P SoC Agent Guide

This repository owns the shared Qualcomm Snapdragon 8s Gen 4 (`SM8735` / `TUNA` and AP-only `SM8735P` / `TUNAP`, `soc_id = 694` rev `1.1`) hardware description, kernel configuration fragment, XNU SoC patch series, and shared platform kits consumed by Format 2 device repositories.

## Read First

| Topic | Required Reading |
| --- | --- |
| SoC ownership | [Select and add SoC support](https://unixnu.com/porting/soc-support) |
| Device tree | [Device tree bindings and ADT conversion](https://unixnu.com/porting/device-tree), [matching](https://unixnu.com/drivers/device-tree-matching) |
| Components | [Component catalog](https://unixnu.com/reference/components), UniXNU `components.toml` |
| Configuration | [Device configuration reference](https://unixnu.com/reference/configuration) |
| Records | [Device porting records](https://unixnu.com/porting/records) |

## Responsibilities

- Keep only shared SM8735 / SM8735P CPU affinities, PSCI conduit, GICv3/ITS ranges, 19.2 MHz architected timer, SMMU, SPMI, QUPv3 GENI, UFS, Adreno 825, USB DWC3, SDHC2, Iris VPU, MDSS, and RPMh RSC resources in `dts/sm8735.dtsi` (with optional peripheral blocks defaulting to `status = "disabled"`).
- Leave board-specific DRAM banks, firmware carveouts, enabled cores/peripherals, panel geometry, and partition layout in each `UniXNU-<device>` repository.
- Remember that `scripts/unixnu/devicetree.py` requires `/psci` at root `/` when multiple CPUs are enabled and rejects any enabled `unixnu,adt-name` node whose physical register base lies below `0x01000000` (16 MiB).
- Keep the repository free of proprietary firmware binaries, local host paths, device serial numbers, or process/sprint labels.
