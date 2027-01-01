# graft

- Multi-SoC, multi-device Linux ARM64 bring-up tree.
- Clean standalone repository with explicit licensing and preserved third-party notices.
- Release images, root filesystems, firmware, credentials and private notes stay outside this repository.

## Layout

- `patches/common/` — SoC-independent kernel patches and `series`.
- `soc/exynos9610/patches/` — Exynos9610 shared kernel patches and `series`.
- `devices/gta4xl/` — Galaxy Tab S6 Lite (SM-P610/SM-P615) profile.
  - `device.toml` — machine-readable device profile.
  - `config/gta4xl.config` — kernel configuration.
  - `patches/` — gta4xl kernel patches and `series`.
  - `bootloader/` — pinned uniLoader patch.
  - `scsc/` — SCSC Wi-Fi/Bluetooth out-of-tree driver patches and import hashes.
- `scripts/` — `.gn` gate and series application tools.
- `series.lock` — SHA-256 lock for patch series, patches, configuration and import hashes.
- `NOTICE`, `LICENSE`, `REUSE.toml`, `LICENSES/` — provenance and licensing.

## Requirements

- Linux 7.3 source tarball: <https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.tar.xz>
- Linux 7.3 tarball SHA-256: `87363c24f10e06321eb362765521094e94471f6bff8bce2d6b3e40f39f004953`
- `patch`, `git`, `reuse`, `genome`.

## Check

- Static gate: `genome check --deny-warnings scripts/check.gn`
- Apply tool static check: `genome check scripts/apply-series.gn`
- Project gate: `genome run -- scripts/check.gn`
- Gate checks series files, patch presence, `series.lock`, REUSE compliance and public-tree policy.

## Apply kernel series

- Apply to a pristine Linux 7.3 tree: `genome run -- scripts/apply-series.gn <linux-7.3-tree>`
- Series order: `patches/common/series`, `soc/exynos9610/patches/series`, `devices/gta4xl/patches/series`.
- Kernel configuration: use `devices/gta4xl/config/gta4xl.config` with `KCONFIG_ALLCONFIG` and `allnoconfig`.
- Device tree target: `exynos/exynos9610-gta4xl-peripherals.dtb`.

## Device profile

- Device: `gta4xl` (`SM-P610`, `SM-P615`), SoC `exynos9610`.
- Kernel release string: `7.3-grafts` (numeric base `7.3`, set by `0264-gta4xl-grafts-release.patch`; kmod depmod requires a numeric major.minor prefix).
- Bootloader: pinned uniLoader upstream commit and gta4xl patch in `devices/gta4xl/device.toml`.
- Release scope: local-only; no binary artifact, firmware blob, secret or rootfs is tracked.

## Licensing

- Original tools, configuration metadata and documentation: GPL-3.0-or-later.
- Kernel, bootloader and SCSC patches, and kernel configuration: GPL-2.0-only.
- Third-party notices are preserved in patches and `NOTICE`.
- Full licence texts are in `LICENSES/`; per-file mapping is in `REUSE.toml`.
