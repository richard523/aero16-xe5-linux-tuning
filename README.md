# Aero 16 XE5 Linux tuning

Hardware-specific notes from an **AERO 16 XE5** (i7-12700H, RTX 3070 Ti Laptop
GPU) documenting a native Linux replacement for Gigabyte Control Center (GCC),
fan and power control, a Turbo preset, NVIDIA clock offsets, and the CPU limits
found by measurement.

This is a focused public extract, not the author's complete system-history
repository.

## Notes

| Note | Contents |
|---|---|
| [GCC replacement](docs/2026-12-18-aorusctl-gigabyte-gcc-replacement.md) | `gigabyte-laptop-wmi` and `aorusctl`, verified fan/charge/boost controls, firmware limitations, Dynamic Boost, and vBIOS research |
| [Turbo, CPU, and GPU](docs/2026-12-18-gcc-turbo-equivalent-cpu-gpu-boost.md) | GCC-to-Linux mapping, `aero-turbo`, boot persistence, load measurements, and the final CPU thermal/multiplier-lock investigation |
| [NVIDIA clock offset](docs/2026-12-18-nvidia-gpu-clock-offset-unlock.md) | NV-CONTROL through a headless Coolbits X server, measured SM-clock changes, risks, and service persistence |
| [CPU RAPL background](docs/cpu-rapl-background.md) | Why both MSR and MMIO power-limit interfaces matter, plus the later correction to the earlier CPU-ceiling conclusion |

## Measured result on the source machine

- **Fans:** the EC holds the last duty written and ignores its firmware curve on
  this chassis. A software curve in `aorusctld` therefore owns temperature-based
  fan control; Turbo pins both fans to full speed.
- **CPU:** the verified stock policy is **80 W PL1 / 115 W PL2**, with the
  performance governor and EPP. Higher RAPL values were writable but did not
  increase clocks. The effective **90°C** thermal target is firmware-locked,
  and turbo-ratio writes were ignored with the overclock lock set. No CPU
  overclock or firmware-protection bypass is included as a persistent setting.
- **GPU:** the stock vBIOS refuses `nvidia-smi -pl`. NV-CONTROL offsets did work:
  **+150 MHz** moved the reported maximum SM clock from **1635 to 1785 MHz**;
  +200 MHz reached 1830 MHz in a short glmark2 run. Long-run stability and the
  Dynamic Boost power payoff were not proven.
- **Boot:** on the source machine, `nvidia-oc.service` and `aero-turbo.service`
  were enabled and verified active after reboot. The GPU offset is a baseline;
  Turbo is a separate mode.

## Safety and scope

These are measurements from **one chassis, BIOS FB09, and the driver/kernel
versions named in the notes**. They are not universal instructions.

- Fan, power-limit, and clock changes can cause overheating, crashes, data loss,
  or hardware damage. Watch temperatures and have a recovery plan.
- The files under `configs/` are **reference snapshots, not an installer**. Do
  not apply profiles wholesale or copy units without reviewing paths, PCI
  addresses, display numbers, and service ownership.
- The public `configs/nvidia-oc.conf` deliberately defaults to `GPU_OC_CORE=0`.
  The source machine's tested value was 150; choosing any nonzero offset is an
  experimental overclock.
- The NVIDIA reference unit retains the original headless Xorg flags, including
  `-ac`. `-nolisten tcp` does not remove local X access implications; review
  those flags before reuse.
- No vBIOS image was edited or flashed. The ROM image is not included. Permanent
  vBIOS flashing and firmware-lock bypasses are outside this repository's
  verified configuration.
- Per-key RGB and GCC's automatic tuning have no equivalent here.

## Reference files

```text
configs/
├── aorusctl/config.toml
├── bin/
│   ├── aero-turbo
│   ├── cpu-governor-switch
│   └── nvidia-oc
├── modules-load.d/aorus-laptop.conf
├── nvidia-oc.conf
├── systemd/
│   ├── aero-turbo.service
│   ├── aorusctld.service
│   └── nvidia-oc.service
└── xorg-nvidia-oc.conf
```

The scripts retain their tested logic; public-facing comments and documentation
links were corrected where later measurements superseded earlier conclusions.

## Privacy review

Unrelated history was excluded. Local username paths, a process ID, battery
cycle count, and device-specific board/SKU identifiers were removed or
generalized. No credentials, tokens, private keys, or ROM images are included.
