# GCC mode by mode: what it actually changes, the Linux equivalent of each, and what "boost CPU / boost GPU" really means on this AERO 16 XE5

Date: 2026-12-18 (00:50 session). Follow-up to
[`2026-12-18-aorusctl-gigabyte-gcc-replacement.md`](2026-12-18-aorusctl-gigabyte-gcc-replacement.md).
System: AERO 16 XE5 (P86XE5), i7-12700H, RTX 3070 Ti Laptop, BIOS FB09, on AC.

The question: research GCC properly, map every mode onto Linux, and work out
how to "Turbo" and boost the processor and the GPU. The answer turned out to be
one part mapping, one part measurement, and one part honest no.

> **Current GPU/Turbo implementation (later on 2026-12-18):** the NVIDIA offset
> uses the existing session display through `nvidia-oc-session`, not a second
> headless Xorg. The old server caused a niri pause and GDM sign-out;
> `AutoAddGPU=false`/`AutoBindGPU=false` did not fix its initial DRM probe and
> were reverted. CPU/fan Turbo and the GPU baseline now start independently.
> See [`2026-12-18-nvidia-oc-session-display-fix.md`](2026-12-18-nvidia-oc-session-display-fix.md)
> for the incident and the full verification table.

## What GCC's modes are documented to change

From Gigabyte's own material and the manual, plus reviews of this exact model:

- **Turbo** - CPU and GPU at their highest frequencies, **fans at 100%**, and on
  some models the GPU power limit is raised an extra ~10 W over "Maximum" mode,
  with **NVIDIA Dynamic Boost** engaged so power is shifted between CPU, GPU and
  GPU memory.
- **Performance / Gaming** - higher CPU/GPU performance, but fans not pinned.
- **Normal** - balanced.
- **Quiet** - low fan noise, performance and thermal headroom given up.

So GCC's Turbo is four things at once: a **fan state**, a **CPU power state**, a
**GPU power state** and the **Dynamic Boost switch**. Nothing in it is a hidden
CPU multiplier or a magic clock - which is why it can be rebuilt from sysfs.

## The one number that decides the GPU question

Gigabyte lists the AERO 16 XE5 GPU as **105 W TGP including Dynamic Boost**;
reviews (Tom's Hardware, Notebookcheck, Trusted Reviews, The Verge) all measure
the *same* 105 W ceiling and none of them see it exceeded in Turbo. That matches
what this machine reports: `power.default_limit` **80 W**,
`power.max_limit` **105 W**. The 25 W gap is the Dynamic Boost budget, not a
configurable power limit.

That is why `nvidia-smi -pl` is refused here: on this vBIOS there is no static
limit to set - the driver hands the running limit to Dynamic Boost. The 80 W is
the base TGP, the 105 W is the ceiling boost may reach.

## GCC -> Linux, interface by interface

| GCC control | What it touches | Linux equivalent | State here |
|---|---|---|---|
| Fan mode normal/silent/gaming | EC fan mode byte (WMI WMBD) | `aorusctl fan mode`, `/sys/devices/platform/aorus_laptop/fan_mode` | works, but see finding 4 of the 12-18 note: the EC holds the last duty |
| Fan 100% / fixed % | EC duty register 0x6B | `aorusctl fan speed`, `fan_custom_speed` | works, 229 = full, 6178 RPM measured |
| Custom 15-point curve | EC curve registers | `aorusctl fan curve` | writes and reads back, **EC ignores it** |
| Temperature-driven fans | GCC's own service loop | `aorusctld` software curve | works, is the fan owner here |
| CPU max performance | RAPL PL1/PL2, governor, EPP, HWP | `cpu-governor-switch`, `aorusctl cpu`, `aero-turbo` | 80 W / 115 W, performance/perf, turbo on |
| GPU power limit | vBIOS TGP + Dynamic Boost | `nvidia-smi -pl` | **refused by this vBIOS** |
| Dynamic Boost | EC `GPU_QBOOST` + `nvidia-powerd` | `gpu_boost` node + `nvidia-powerd.service` | both available, 0-2 verified |
| GPU clock ceiling | SM clock table | `nvidia-smi -lgc` / `-rgc` | verified; already maxed in load |
| GPU clock offset | NV-CONTROL/Coolbits | `nvidia-oc-session` through the existing session display + root | **works**: 1635 -> 1785 MHz; no second Xorg |
| Battery charge limit | EC 0x65/0x64 | `aorusctl fan charge-limit` | verified both ways |
| Per-key RGB | GCC renders it on Windows | OpenRGB, basic effects only | no equivalent for per-key |
| Auto-OC / "AutoDriver" | GCC's own tuning loop | none | manual only |

## "Boost the processor" - measured result and correction (2026-12-18 07:24 UTC)

The earlier **"80 W is the ceiling"** conclusion was incomplete. The power
registers are writable above 80 W, but raising them does **not** produce a
useful CPU clock increase on this machine. The limiting factor is temperature,
and the firmware also locks the turbo-ratio tables. No CPU increase was
persisted.

The first measurements also established that this was not a new CPU turbo
capability: `no_turbo=0`, `max_perf_pct=100`, `hwp_dynamic_boost=1`, and
performance governor/EPP were already set before this work, with the stock
80/115 W policy already in place. Intel Turbo Boost was therefore already
enabled; `aero-turbo` did not discover a hidden CPU overclock.

Measurements and probes:

- The original state was restored and re-verified after every test: MSR `0x610`
  and MMIO `0xfedc59a0` are both exactly `0x0042839800df8280`; both sysfs RAPL
  domains read **PL1 80 W / PL2 115 W**, with windows `55967744/2440 µs`.
  `intel_pstate` remains `performance`/`performance`, `no_turbo=0`,
  `max_perf_pct=100`, and `hwp_dynamic_boost=1`.
- Both RAPL interfaces accepted PL1 values of 90/100/115/140 W and PL2 up to
  200 W despite publishing `max_power_uw=45 W`. All-core OpenSSL loads at
  80/115 W averaged about **3337 MHz at 89-92°C**; 90/130 W and 100/140 W
  averaged about **3246/3256 MHz at 90°C**. Extending the PL2 window to 5 s or
  28 s also did not improve clocks. Higher power-limit numbers are therefore
  not a CPU overclock here.
- A final 10-second all-core turbostat sample showed **3502 MHz Avg_MHz**,
  **3511 MHz Bzy_MHz**, **89°C PkgTmp**, **106.11 W PkgWatt**, and **1010
  CoreThr** events. `CoreThr` is the core thermal-throttle counter; this is
  direct evidence of thermal throttling, not an unused power ceiling. Different
  runs are not a benchmark comparison.
- `MSR_IA32_TEMPERATURE_TARGET` (`0x1a2`) is `0x8a640000`: TjMax is 100°C,
  the TCC offset is 10°C, so the effective target is **90°C**. Bit 31 is set;
  the kernel's `intel_tcc_set_offset()` rejects writes when that lock bit is
  set. No TCC write was attempted.
- The P-core ratio table (`MSR 0x1ad`) is `0x292929292c2c2f2f` (up to 4.7 GHz
  on 1-2 P-cores, 4.1 GHz with more active), and the E-core table (`0x650`) is
  `0x2121212123232323`. Although `MSR_PLATFORM_INFO` bit 28 is set, the
  separate `MSR_FLEX_RATIO` (`0x194`) value `0x110000` has **OC_LOCK bit 20
  set**. Identical writes succeeded, but temporary one-step ratio increases
  read back unchanged on both tables; both were immediately restored exactly.
  Thus the ratio tables are not an available overclock route.
- An earlier temporary experiment cleared only the duplicate MMIO PL1/PL2
  enable bits while leaving the MSR limits in place. It produced about **100.6
  W and 3448 MHz versus 3337 MHz baseline** (roughly 3%) at 89-90°C, but that
  bypasses a firmware protection. It was **not persisted**, and both registers
  were restored exactly.

**Result:** there is no safe, firmware-supported CPU clock increase to add to
`aero-turbo`. CPU Turbo means keeping the governor/EPP/turbo settings at their
maximum and the verified stock 80/115 W policy; it does not mean a higher
multiplier or a higher thermal target. The GPU's separate, verified **+150 MHz
core offset** remains enabled and boot-persistent.

## "Boost the GPU" - and the measurement that reframes it

This is the part worth keeping. With glmark2 running on the dGPU
(`__NV_PRIME_RENDER_OFFLOAD=1`, 1280x720, `--run-forever`):

```
util 97%   power 41-42 W   sm 1635 MHz   pstate P0   SW power cap: Not Active
```

`clocks.max.sm` is **1635 MHz**, and a plain GL workload already sits at
1635 MHz while drawing **42 W of an 80 W budget**. Two conclusions:

1. **`nvidia-smi` has no clock headroom** - but the *driver* does. The card
   reaches its stock SM ceiling (1635 MHz) at half the power budget, and `-lgc`
   can only cap. **CORRECTION (01:05, same night):** NV-CONTROL clock offsets
   *do* work on this GPU through NV-CONTROL as root, and moved the ceiling
   1635 -> 1785 MHz (+150) / 1830 MHz measured (+200). The original headless
   Coolbits X server was replaced by the existing session display after it
   caused a niri sign-out. See
   [`2026-12-18-nvidia-gpu-clock-offset-unlock.md`](2026-12-18-nvidia-gpu-clock-offset-unlock.md)
   and [`2026-12-18-nvidia-oc-session-display-fix.md`](2026-12-18-nvidia-oc-session-display-fix.md).
2. **The 80 W cap only matters for compute-heavy work** (heavy shaders, RT,
   CUDA, high-resolution gaming with all effects). That is exactly where
   Dynamic Boost's extra 25 W would land, and exactly the case a spinning cube
   cannot recreate.

Verified available for the GPU, today: `nvidia-smi -lgc`/`-rgc` (works),
`--lock-memory-clocks`/`--reset-memory-clocks` (works). Verified dead:
`nvidia-smi -pl` (vBIOS refusal), `nvidia-smi -ac` (**deprecated** in 620.x -
"Requested functionality has been deprecated"), and unprivileged
`nvidia-settings` offset writes (permission denied). Root writes through the
existing session's NVIDIA NV-CONTROL target do work; the helper handles the
temporary authorization and cleanup.

## The Turbo entry point: `aero-turbo`

Written because every piece existed but nobody could run "Turbo" in one step,
and because the fan daemon has to be stepped around.

```sh
sudo aero-turbo on      # GCC Turbo: fans 100%, PL 80/115, perf governor/EPP,
                        # no_turbo off, max_perf 100, EC gpu_boost 2, clocks unlocked
sudo aero-turbo off     # back to the curve daemon + AC/battery policy + boost 0
aero-turbo status       # what is set now, and what this firmware refuses
```

`on` refuses to run on battery (GCC does not do Turbo on battery either, and the
battery policy caps the CPU at 35 W). `--battery` is an explicit manual override
for both CPU/fan Turbo and the GPU offset; it remains active until `off` or AC
returns. The old argument check was corrected so the override is actually
honored.

Verified live: `on` -> `fan_mode=5`, duty `229`, **6160 / 6108 RPM**,
`gpu_boost=2`, governor `performance`, both RAPL domains `80000000` /
`115000000`. `off` -> `gpu_boost=0`, policy restored, `aorusctld` back in
control at duty 185 (~5300 RPM) as the EC cooled.

**Bug found and fixed in the off path:** it started `aorusctld` *before*
`aorusctl reset`. `reset` rewrites the fan mode, and `aorusctld` deliberately
stands down and exits when someone else picks a fan mode - so the first version
left the daemon `inactive`, the EC holding duty 151, and nothing watching the
temperature. That is the exact failure mode this EC is prone to. Order is now:
reset -> power policy -> boost off -> **daemon last**, and it was re-tested
(daemon `active`, duty tracking at 88 C).

## Boot persistence (added 01:15 on request)

`aero-turbo.service` is **enabled** (`WantedBy=graphical.target`, `Type=oneshot`,
`RemainAfterExit=yes`) and runs `aero-turbo on`; `ExecStop` runs `aero-turbo off`.
Ordering is deliberately split. Turbo starts `After=graphical.target
cpu-performance.service aorusctld.service` and wants the CPU policy service, so
the power policy and fan daemon are ready before Turbo takes the fans over (it
stops `aorusctld`, which would otherwise re-assert its curve within ~2 s).
`nvidia-oc.service` applies the GPU baseline independently through the existing
session display; Turbo has no `After=` or `Wants=` dependency on it. This keeps
a display wait from delaying CPU/fan Turbo and keeps the retired headless Xorg
out of boot. `ExecStart` carries a leading `-` because booting on battery must
not leave a failed unit - `aero-turbo` refuses there on purpose.

## Automatic AC/battery policy

`99-z-aero-turbo-power.rules` starts `aero-turbo-power.service` after the normal
CPU governor rule on Mains power events. On unplug, the handler stops
`aero-turbo.service` and `nvidia-oc.service` **without disabling them**. The
former restores the existing fan/CPU policy and sets EC boost to 0; the latter
writes zero GPU offsets. On AC return, the handler restarts only units that are
still enabled, restoring both Turbo and the GPU offset. Manually disabled units
stay off.

The handler records the last power state in `/run/aero-turbo/power-state` and
avoids repeated AC restarts. A manual `--battery` override is recorded in
`/run/aero-turbo/battery-override`; battery events leave that override alone,
and AC return removes it. At boot on battery, `aero-turbo on` refuses the CPU/fan
preset and `nvidia-oc.service` uses `--ac-only` to skip the GPU offset. A later
AC event restarts the enabled units. The power service is event-triggered, not a
polling daemon.

Verified with mocked AC input and real systemd jobs: unplug left both units
inactive but enabled, restored the fan daemon, set EC boost to 0, and cleared
the GPU table to 1635 MHz. AC return restored active units, 1785 MHz, EC boost
2, PL1/PL2 80/115 W, and fan duty 229. The manual override survived a battery
event and was removed on AC; manual battery-off cleared the GPU and disabled
both units. The same niri process and login session remained active throughout,
with no Xorg process or new DRM errors.

Running state after enabling on AC (the intended AC boot state; see the reboot caveat below):

```
aero-turbo.service   active / enabled      nvidia-oc.service  active / enabled
fans  mode=5 duty=229 5528-6108 RPM        gpu_boost=2  max SM 1785 MHz
cpu   PL1/PL2 80/115 W on BOTH RAPL domains, governor/epp = performance
aorusctld            inactive (stood down by design, still enabled)
```

A reboot at 2026-12-18 01:04 confirmed both units active/enabled and the GPU
maximum SM clock at 1785 MHz **with the previous headless GPU unit**. It
predates the session-display redesign and is not a reboot test of the current
units.

Undo: automatic battery stops do not disable either unit. Manual
`sudo aero-turbo off` disables `aero-turbo.service`; on battery it also clears
and disables `nvidia-oc.service`, so AC will not silently restore a manually
disabled setup. On AC, the independent GPU baseline is left alone; use
`sudo nvidia-oc off` or disable `nvidia-oc.service` to remove it.

Three more bugs this round, all from testing rather than reading:
- the guard used `systemctl is-unit-active`, **which is not a command**
  ("Unknown command verb"), so `aero-turbo off` never tore the boot unit down -
  now `is-active --quiet`.
- `systemctl restart aorusctld` inside the unit's `ExecStop` **deadlocked**:
  nested job, "Stopping timed out. Terminating." after 10 s. Now `--no-block`,
  plus `TimeoutStopSec=30`.
- with `--no-block` the daemon races: it deliberately stands down when the fan
  mode changes underneath it, and my overlapping cycles made it yield and then
  hit its own `StartLimitBurst` (`failed: start-limit-hit`, fans left on a stale
  duty 151). `off` now does `reset-failed`, restart, wait, verify, retry, and
  warns if the daemon still does not come back.

## Session-disruption fix and current verification

The old `nvidia-oc.service` started headless `Xorg :2`. Its initial probe
enumerated both the NVIDIA and Intel DRM devices; niri then logged `Page flip
commit failed ... Permission denied`, paused for about six seconds, and GDM
presented a greeter. `AutoAddGPU=false` and `AutoBindGPU=false` were tested and
failed because the initial probe happens before any screen exists; both changes
were reverted.

The replacement helper uses the active user-owned `:0` display, temporarily
authorizes root with `xhost`, writes and reads back the NV-CONTROL offsets, and
revokes root afterward. It never starts Xorg. Service restarts plus manual
`nvidia-oc off`/`on`/`set` and `aero-turbo off`/`on` all kept the same niri
process and login session, produced no new DRM/page-flip errors, and left no
Xorg process or root xhost entry. Off returned the GPU table to 1635 MHz; on
restored +150 MHz/1785 MHz. Final readback was PL1/PL2 80/115 W on both RAPL
domains, performance governor/EPP, fan duty 229, EC `gpu_boost=2`, and both
units active/enabled. On AC, manual `aero-turbo off` leaves the separate GPU
baseline intact; the automatic battery policy clears and restores it as described above.

A real reboot has not been performed since this redesign. The session helper
waits up to 120 seconds for an active user-owned NVIDIA display; without a
login it can fail rather than falling back to the disruptive headless server.
See [`2026-12-18-nvidia-oc-session-display-fix.md`](2026-12-18-nvidia-oc-session-display-fix.md)
for details.

## What this cannot do, stated plainly

- **No safe CPU clock increase found**: higher PL values are writable but
  thermally ineffective; the TCC offset and turbo-ratio tables are locked. The
  CPU remains at the verified stock 80/115 W policy, and no firmware-protection
  bypass was persisted. Undervolt was not attempted.
- **No GPU power limit change**: the vBIOS refuses, and no static limit exists
  to set - only Dynamic Boost's 25 W budget. Clocks are a separate matter and
  *are* raisable (see the correction above and the clock-offset note).
- **No proven Dynamic Boost gain yet**: the mechanism is in place and supported,
  but GL-class load peaks at 42 W, so the 80 -> 105 W step remains unmeasured.
  A compute-heavy title is the only honest test. The open-source in-memory vBIOS
  route (previous note) is what would change the *base* TGP; nothing else will.
- **No per-key RGB, no Auto-OC**: GCC does both in software on Windows.

## Files

- `/usr/local/bin/aero-turbo` (`on [--battery]` / `off` / `status`)
- `/usr/local/bin/aero-turbo-power` and `/etc/systemd/system/aero-turbo-power.service` (automatic AC/battery policy)
- `/etc/udev/rules.d/99-z-aero-turbo-power.rules` (Mains event trigger)
- `/usr/local/bin/nvidia-oc-session` (current session-display GPU helper)
- `/usr/local/bin/nvidia-oc` (compatibility wrapper)
- `/etc/systemd/system/aero-turbo.service` and `nvidia-oc.service` (independent boot units)
- `2026-12-18-nvidia-oc-session-display-fix.md` (sign-out root cause and verification)
- `glmark2` installed (load generator used for the 97% / 42 W measurement)
