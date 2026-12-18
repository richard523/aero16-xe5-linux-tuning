# CPU RAPL background: two power-limit interfaces

Date: 2026-11-29; corrected with follow-up measurements on 2026-12-18.
System: AERO 16 XE5, i7-12700H, CachyOS.

## Earlier finding

Two Linux powercap interfaces exposed different package power limits:

- `/sys/class/powercap/intel-rapl:0` (MSR) read **80 W**.
- `/sys/class/powercap/intel-rapl-mmio:0` (MMIO) read **45 W** and was the
  enforced limit in that kernel/firmware state.

The package measured about **45.2 W**, with P-cores held near 2.9 GHz. Writing
80 W to the MMIO constraint raised the measured package power to about **79.3 W**
and allowed higher clocks. This established that reading only one interface can
misreport the effective policy.

The persistent CPU policy therefore wrote both interfaces: **80 W on AC** and
**35 W on battery**. A reference copy is included at
[`configs/bin/cpu-governor-switch`](../configs/bin/cpu-governor-switch).

This was a measurement on one system, not a claim that MMIO is always the
enforced interface on every kernel or Intel platform.

## Later correction: writable limits were not a CPU overclock

Follow-up testing on 2026-12-18 found that both interfaces accepted higher PL1
and PL2 values despite publishing a 45 W maximum. Those higher values did not
produce a useful clock increase:

- All-core loads remained around 3.2-3.5 GHz and 89-92°C.
- Turbostat recorded **1010 core thermal-throttle events in 10 seconds** at
  about 89°C.
- `MSR_IA32_TEMPERATURE_TARGET` reported a 100°C TjMax minus a 10°C offset,
  with the offset lock bit set: an effective **90°C** target.
- Temporary one-step writes to the P-core and E-core turbo-ratio tables read
  back unchanged. `MSR_FLEX_RATIO` had the overclock lock bit set.

All tested registers were restored exactly. The verified persistent CPU policy
remained **80/115 W**, and no thermal-lock or multiplier-lock bypass was saved.

See the [full Turbo and CPU investigation](2026-12-18-gcc-turbo-equivalent-cpu-gpu-boost.md)
for commands, raw register values, load results, and the separate temporary MMIO
experiment that was deliberately not persisted.
