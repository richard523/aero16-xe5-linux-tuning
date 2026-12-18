# GCC replacement on the AERO 16 XE5: gigabyte-laptop-wmi + aorusctl, and the four things this firmware refuses

Date: 2026-12-18 (00:20-01:00 session)
System: AERO 16 XE5 (P86XE5), i7-12700H, RTX 3070 Ti Laptop, BIOS FB09,
CachyOS, kernel 7.3.7-2-cachyos, Secure Boot off, on AC throughout.

Goal: replace Gigabyte Control Center on Linux - fan modes and curves, battery
charge limit, CPU power limits, GPU power/clocks, plus a "Turbo" preset - using
the `gigabyte-laptop-wmi` kernel module (AUR) and `aorusctl`.

Everything below is measured on this machine. Four items from the plan did not
survive contact with the hardware and are recorded with the evidence that
killed them.

## What was installed

| Piece | Version | Source |
|---|---|---|
| `gigabyte-laptop-wmi-dkms-git` | 0.2.0.r28.g0fe01a8-1 | AUR, built with `makepkg` + `pacman -U` |
| `aorusctl` | 0.2.0 (git 3e25429) | upstream `vladkoisnych/aorus-laptop-control`, `sudo ./install.sh --no-driver` |

Built the AUR package with `makepkg` rather than `yay -S`/`paru -S` on purpose:
both helpers run a full sysupgrade first, and this box deliberately keeps
weekly updates off. The package is the same one the helpers would produce; the
Arch `dkms` pacman hook picked it up on install and built it for all three
installed kernels (7.3.7-2-cachyos, 6.18.66-2-cachyos-lts,
7.4.0-rc5-2-cachyos-rc) with no manual `dkms` step.

`aorusctl` was installed with `--no-driver` (the module comes from the AUR
package) after `--check` dry-run. Its three systemd units are installed but
left disabled by the installer; what was enabled afterwards is the decision of
this session, listed below.

Version skew worth knowing: the AUR `-git` package builds master HEAD
(`0fe01a8`), which is 28 commits newer than the commit aorusctl pins
(`8abb665`, an ancestor). The sysfs interface names match between them
(`fan_mode`, `fan_custom_speed`, `fan_pwm`, `charge_mode`, `charge_limit`,
`gpu_boost`, `fan_curve_index`, `fan_curve_data`, `battery_cycle`,
`light_sensor`, `power_on_time`, `has_dgpu_ejector`, `usb_charge_s*_toggle`),
and every one of them was exercised below.

## Why it binds at all (checked before installing anything)

DMI matches the driver's `DMI_EXACT_MATCH_GIGABYTE_LAPTOP_FAMILY("AERO")`:
`board_vendor=GIGABYTE`, `product_family=AERO`, `product_name=AERO 16 XE5`.
All three WMI GUIDs the driver needs are present as devices:
WMBC `ABBC0F6F-8EA1-11D1-00A0-C90629100000-1`, WMBD
`ABBC0F75-...-2`, event `ABBC0F72-...-3`. Secure Boot is off (efivars
`SecureBoot` = 0, `sig_enforce` = N) and `mokutil` is not even installed, so no
MOK work was needed.

Load was done with the boot autoload temporarily moved aside
(`/etc/modules-load.d/aorus-laptop.conf` -> `.hold`) so that a bad first EC
talk could not turn into a boot loop, then `modprobe aorus-laptop` by hand.
The kernel log took exactly four informational lines, and nothing else since:

```
aorus_laptop: Newer model detected, using new silent fan mode ID
aorus_laptop: Dual fan speed control required
aorus_laptop: Using new light sensor method
aorus_laptop: AORUS WMI kernel driver started
```

The autoload file went back afterwards, and the boot path itself was then
tested without rebooting: `modprobe -r aorus_laptop` (0 instances in
`/proc/modules`), `systemctl restart systemd-modules-load`, module back with
all 22 sysfs nodes present.

## What the machine actually exposes

At load: `fan_mode=4`, `fan_pwm=115`, `fan_custom_speed=115`,
`charge_mode=0`, `charge_limit=97`, `gpu_boost=0`, `battery_cycle=<value omitted>`,
`light_sensor=247`, `has_dgpu_ejector=0`. New hwmon device `aorus_laptop`:
`fan1_input`/`fan2_input` (3724 / 3737 RPM at load), `pwm1`/`pwm2`,
`temp1/2/3_input` (EC CPU 65 C, GPU 56 C, board 65 C at the time).

## Verified working

- **Fan fixed duty.** `aorusctl fan mode fixed` + `fan speed 100` ->
  `pwm 229/229`, RPM 3717 -> **6178/6143**. 229 is the EC's top of scale.
- **Custom curve register.** 8-10 points written and read back exactly as
  written. (The EC then ignores them - see finding 4.)
- **Battery charge limit.** 80 -> reads back 80 with `charge_mode=1`; 97 ->
  one move back to 97. `battery_cycle=<value omitted>` read correctly.
- **EC Dynamic Boost knob.** `gpu_boost` 0 -> 2 -> 0, accepted and read back.
- **RPM sensors** via the module's hwmon (see above), no `nbfc`/`lm-sensors`
  glue needed.
- **`aorusctl reset`** restored every touched knob exactly (fan custom 50%,
  charge_mode 0, charge_limit 97, max_perf 100, no_turbo 0, governor
  performance, epp performance, gpu_boost 0, fan mode auto).

## Finding 1: the NVIDIA power limit is a dead knob on this vBIOS

`nvidia-smi -q -d POWER` advertises Current 80 W, Default 80 W, **Max 105 W**,
Min 1 W - which looks like 25 W of headroom. It is not:

```
$ sudo nvidia-smi -pl 105
Changing power management limit is not supported for GPU: 00000000:01:00.0.
Treating as warning and moving on.
$ nvidia-smi --query-gpu=power.limit,power.default_limit,power.max_limit --format=csv
power.limit [W], power.default_limit [W], power.max_limit [W]
[N/A], 80.00 W, 105.00 W
```

`power.limit` reads N/A and stays that way. On this stock vBIOS, the raw
`nvidia-smi -pl <watts>` recipe in the GCC-replacement plan simply does nothing
here. The only remaining GPU-power lever is the EC/firmware one (`gpu_boost`)
and Dynamic Boost.

## Finding 2: Dynamic Boost is enabled - the scary log line was about the battery

`nvidia-powerd` was masked (symlink to `/dev/null`, dated May 2026 - a
deliberate choice, undocumented until now). It was unmasked and enabled for
this test. It starts, connects to D-Bus, and then logs:

```
nvidia-powerd: ERROR! Client (presumably SBIOS) has requested to
disable Dynamic Boost DC controller
```

**CORRECTION (same session, 00:40): this was first written up as "the SBIOS
refuses Dynamic Boost, so powerd provides nothing". That conclusion was
wrong.** The `DC` in that message is DC power = battery, and disabling Dynamic
Boost on battery is the normal behaviour on essentially every laptop: NVIDIA's
own Dynamic Boost documentation states the feature only operates on AC. The
authoritative support flag agrees, and it says supported:

```
$ sudo cat /proc/driver/nvidia/gpus/*/power | grep -i boost
Notebook Dynamic Boost:     Supported
```

Also tested: setting the EC's `gpu_boost` to 2 (the QBOOST switch aorusctl
exposes) does **not** change or clear the message, so that knob is not what
gates it. We are on AC (`/sys/class/power_supply/ADP1/online` = 1) throughout.

So: powerd runs, the GPU reports Dynamic Boost support, and the only complaint
is about a battery-only path. **What is still unproven is the payoff** - nobody
has watched this GPU draw more than 80 W, because no workload heavy enough was
run (see the research section: `vkcube` reached 29% util / 26 W). Enabling it
costs nothing and is kept. Watch it against the Xid-109 history if it engages
under real load (one Xid-109 CTX SWITCH TIMEOUT fired tonight at boot+2301 s,
i.e. before this module was loaded and unrelated to it). Revert if wanted:
`sudo systemctl disable --now nvidia-powerd && sudo systemctl mask nvidia-powerd`.

## Finding 3: aorusctl's RAPL clamp would have thrown away 35 W

`aorusctl` clamps every RAPL write to the domain's published
`constraint_0_max_power_uw`. On this firmware **both** `intel-rapl:0` and
`intel-rapl-mmio:0` publish **45 W** while the limit that actually binds lives
at 80 W (see cpu-rapl-background.md for the earlier MMIO finding).

Consequence, had the shipped profiles been used as-is: `profiles.gaming`
(`cpu_pl1 = 55`) and `profiles.balanced` (`cpu_pl1 = 45`) would have written
**45 W into both domains** and pinned the package there - a previous
CPU-starvation incident in November. The shipped
`config.toml` also documents "measured ranges" for an AORUS 16X ASG (55 W MMIO
ceiling), which are wrong for this chassis.

Fix applied: **every `cpu_pl1`/`cpu_pl2` key was removed from every profile**
in `/etc/aorusctl/config.toml`; the header comment now records this machine's
real numbers and says why. CPU power limits stay where they already were and
have one owner: `/usr/local/bin/cpu-governor-switch` (80 W AC / 35 W battery,
written to **both** RAPL interfaces by `cpu-performance.service`). Verified
before and after applying a profile: both domains still `80000000` /
`115000000`, and `aorusctl status` showed the package drawing **95.2 W at
3558 MHz** under load, so the PL2 burst window is real and untouched.

`platform_profile` is also absent on this machine (no
`/sys/firmware/acpi/platform_profile`), so that key is inert too.

## Finding 4: this EC runs no fan table - it holds the last duty written

This is the one that changed the design, and it contradicts the plan's
"`sudo aorusctl fan auto` hands the fans straight back to the firmware".

Measurements, all at steady state on AC:

1. **Firmware modes read back but do not change duty.** `silent` (mode 1),
   `gaming` (mode 2) and `normal` (mode 0) each read back correctly, and at a
   fixed temperature all three held `pwm 115/115`, ~3700-3800 RPM.
2. **The EC does not react to temperature.** Switched to `silent` and the EC
   CPU sensor fell 88 -> 62 C over ~40 s: the fans stayed at 115 (50%),
   3750 RPM the whole way down.
3. **The stored duty register is what the fans follow, in any mode.**
   In `normal` mode, `echo 60 > fan_custom_speed` immediately moved the fans to
   `pwm 60/60`, **2173 RPM**. So mode is cosmetic; `fan_custom_speed` is the
   real control.
4. **The 15-point curve register is ignored.** A curve topping out at 100% was
   written and read back, mode switched to `custom`; at 89-90 C the fans stayed
   at the stored 60 (26%), 2167 RPM. Writing curve points does not make the EC
   follow them.

So on this chassis there is no firmware fan curve reachable through the WMI
interface: whatever duty was last written stays, whatever the temperature. A
manual duty left low is a thermal hazard, and "hand it back to the firmware"
is not a safe resting state.

**Design consequence:** temperature-driven fan control has to live in software,
which is exactly what `aorusctld` is for - it reads the hottest of package /
GPU / EC sensors and drives duty directly. It is now the fan owner:

- `aorusctld.service` enabled. Curve calibrated against the pre-existing
  behaviour (NBFC held a flat 50% at 87 C) so it is never less airflow than
  that, with hysteresis 3 C, `guard_temp 90` -> 100%, `min_speed 20`:
  `[0,0] [50,0] [60,20] [70,40] [78,55] [84,70] [88,85] [92,100]`.
- Verified modulating live: 179 -> 229 -> 185 -> 156 as the package touched
  91 C and came back down, with the fans between 4856 and 5170 RPM.

## The conflict nobody documented: NBFC was the fan owner

`nbfc-linux 0.4.1-1` was **enabled and running** with
`SelectedConfigId = "Gigabyte Aero16"`, driving the EC through `ec_sys` raw
register writes. Nothing in the original notes mentioned it. It stepped on the module:
with NBFC running, `fan speed 100` stored 229 and `fan_mode` read 5, but the
duty was rewritten back to **115/50% within seconds** (3717 RPM, unchanged).
With NBFC stopped the identical write gave 229/229 and 6178 RPM.

The conflicting service was **retired, package kept**:
`sudo systemctl disable --now nbfc_service` (re-enable with
`sudo systemctl enable --now nbfc_service`, but it will fight `aorusctld`).
`fancontrol` and `thermald` are inactive; `power-profiles-daemon` stays masked;
`tuxedo-drivers`' `uniwill_wmi`/`tuxedo_keyboard` load but do not bind this
board.

## Resulting ownership map

| Knob | Owner now |
|---|---|
| CPU PL1/PL2 (MSR + MMIO) | `/usr/local/bin/cpu-governor-switch` via `cpu-performance.service` (80 W AC / 35 W battery) |
| Fans (duty, thermal guard) | `aorusctld.service` + software curve in `/etc/aorusctl/config.toml` |
| Governor / EPP / turbo / max_perf_pct | `cpu-performance.service` at boot, `aorusctl profile` on demand |
| Battery charge limit | on demand only (`aorusctl fan charge-limit N`), currently 97%, mode 0 |
| GPU power limit | nobody - not settable on this vBIOS |
| GPU clocks / Dynamic Boost | `aorusctl gpu clocks`, `aorusctl gpu boost` on demand |
| RGB / per-key | not possible; hardware only does basic effects (OpenRGB) |

`aorusctl-profile.service` was deliberately **left disabled**: its fallback
profile would apply `governor = "powersave"` at boot and undo the AC
performance setting `cpu-performance.service` makes.

`aorusctl-web.service` left disabled (dashboard on demand: `sudo aorusctl web`).

## Turbo

`[profiles.turbo]` was added to `/etc/aorusctl/config.toml`:
`fan_mode = fixed`, `fan_speed = 100`, `max_perf_pct = 100`, `turbo = true`,
`governor = performance`, `epp = performance`, `gpu_boost = 2` - and
deliberately **no** `cpu_pl1/pl2` (finding 3) and no `platform_profile`
(absent).

Because `aorusctld` re-asserts the curve within a couple of seconds, Turbo must
take the fans over first (aorusctl itself prints this warning in `status`):

```sh
sudo systemctl stop aorusctld            # let go of the fans
sudo aorusctl profile apply turbo        # fans pinned 100%, governor/EPP, gpu_boost 2
sudo systemctl start aorusctld           # back to the temperature curve
```

Measured with Turbo applied: `fan_mode=5`, `fan_custom_speed=229`,
`pwm 229/229`, **5989-6196 RPM** both fans, EC CPU sensor 87 -> 83 C while the
package was held at 80 W. CPU power stays at the 80 W ceiling regardless -
Turbo changes cooling, governor/EPP and the EC boost knob, not the power limit,
because the power limit is already at the highest value this firmware actually
enforces.

Undo everything this tool did at any point: `sudo aorusctl reset`.

## Open-source routes to more GPU power (research, 00:40-00:55 - nothing applied)

The 80 W default is a vBIOS/firmware number, not a driver one, so every route
below either goes around the vBIOS or changes it. Ranked by risk.

### 0. What already works, no risk

Verified live on this GPU: `sudo nvidia-smi -lgc <min>,<max>` (lock/cap the SM
clock; `clocks.max.sm` = 1635 MHz here), `sudo nvidia-smi -rgc` to release it,
and `sudo nvidia-smi --lock-memory-clocks 6001,6001` /
`--reset-memory-clocks`. These *cap*, they never raise, and they survive
nothing - no persistence. Useful for heat, useless for the ceiling.

### 1. Dynamic Boost (free, no vBIOS work) - enabled, payoff unmeasured

`Notebook Dynamic Boost: Supported`, `nvidia-powerd` running on AC, `power.
max_limit` 105 W. If it engages under a GPU-bound load, the card should be able
to go from 80 W to ~105 W with no image changes at all - that is exactly what
the 105 W ceiling existing while the default is 80 W means. Not proven here:
`vkcube` on GPU 1 (Wayland, discrete) only reached 29% util / 26 W / 390 MHz
before the sample window closed, far from the cap. A real game or benchmark is
the test, not a spinning cube. **This is the first thing to try and it is free.**

### 2. Panchovix VIX editor + Linux VIX loader (open source, in-memory, no flash)

- Loader: `github.com/Panchovix/nvidia-linux-vbios-vix-loader` (94 stars,
  pushed 2026-12-16). Patches NVIDIA's **open** kernel modules so GSP firmware
  starts with an edited image held in memory; the flash chip is never written.
  It installs as a separate boot entry with the normal entry kept as fallback,
  and rebuilds after kernel updates.
- Editor: `github.com/Panchovix/nvidia-vbios-vix-editor` (254 stars) - supports
  **Ampere GA1XX**, which is this GA104.
- Why it matches this box specifically: it needs driver 615.x/620.x open kernel
  modules and lists **620.85.02 as a tested version** - that is our exact
  driver (`NVRM version: NVIDIA UNIX Open Kernel Module ... 620.85.02`,
  `nvidia-open-dkms`). Arch/CachyOS with a package-manager driver is the
  "experimental, users report it working on CachyOS" tier.
- Ampere GA102-GA107 (ours) has a 512 KiB GSP load limit, so the payload must
  be relocated: `nvbios normalize edited.rom gpu0.bin --representation
  ampere-relocated-v1` (editor 0.1.9+). Oversized images are refused at
  preparation rather than silently running the stock ROM.
- The field that matters for *us*: laptop ROMs leave the TGP entry empty, which
  is why `nvidia-smi -pl` answers "not supported". The editor's **Expose
  runtime power limit** (experimental on Ampere, under "Show advanced
  XOC-style fields") fills that entry in so current drivers accept `-pl` again,
  "as drivers up to R525 did by themselves on Turing and Ampere laptops". Its
  power fields on laptops are **Board power ceiling** (the cap),
  **Boot default board power** and **Notebook base TGP** (the base Dynamic
  Boost adds to) - the docs say to raise the three together, boot default by as
  much as the base TGP, base TGP never above the ceiling.
- Precedent, and the honest caveat: on an RTX 3050 6GB Laptop GPU (Ampere)
  raising boot default + ceiling did let it draw above stock; on a RTX 3050 Ti
  Laptop the same change gained "only a few watts", blamed on a low NVVDD
  output current limit (45 A vs 90 A). Untested on any Ampere laptop by the
  loader, and the laptop VRM/cooler/adapter were sized for 80 W + 25 W boost.

### 3. nvflashk (permanent flash) - last resort

`github.com/notfromstatefarm/nvflashk` (487 stars, last pushed 2023) patches
nvflash to ignore signature/board-ID checks so a modified or donor vBIOS can be
written to the chip. This laptop has no dual-BIOS switch as far as we know, so
a bad image means a software-recovery or service job, not a flick of a switch.
Not worth it before #2 has been tried in memory.

### 4. Neighbours that do not help here

- **LACT** (`github.com/ilya-zlobintsev/LACT`, open source, NVML/VF-curve
  support for NVIDIA) - a nicer front end, but it asks the same NVML call that
  already answers "not supported" on this vBIOS. It would start working after
  #2 exposes the runtime limit.
- **`nvidia-settings` + Coolbits** (`Option "Coolbits" "28"`) can do clock
  offsets, but needs an X screen owned by the NVIDIA driver; this box runs niri
  (Wayland), and nvidia-settings cannot drive the GPU through XWayland here.
- **Downgrading to driver 525** is a recurring forum suggestion; it would mean
  dropping 620.85.02's fixes on a GPU with an Xid-109 history - not a trade
  worth making.

### The ROM to work from

Dumped read-only (`/sys/bus/pci/devices/0000:01:00.0/rom`, echo 1 -> copy ->
echo 0), 65024 bytes, `55aa` signature, `Version 94.04.7F.00.40`, dated
12/13/21. A local read-only backup was retained; the ROM image itself is not
included in this public repository. SHA-256:
`351cb37b195a228c97f044d6d5bd0f973755e62252a075329d36a58f71799d7b`.
Also matches `nvidia-smi --query-gpu=vbios_version`.

**Nothing in this section was applied**: no editor downloaded, no boot entry
patched, no image edited, no flash. The vBIOS is untouched; only a copy was
taken.

## Honest gaps

- **No reboot was performed during this initial session.** The boot path was
  verified by removing the module and restarting `systemd-modules-load` (module
  returns, all nodes
  present), which exercises the same unit that runs at boot, but the cold-boot
  case with `aorusctld` racing `cpu-performance.service` is unproven. Nothing
  in either unit touches the other's knobs.
- **The EC's cold-boot duty is unknown.** Because the EC holds the last written
  duty, the first seconds of a boot depend on whatever the firmware starts
  with until `aorusctld` writes its first value (~1-2 s). It cannot be worse
  than the state this machine shipped in.
- **Turbo was not torture-tested.** Peak observed tonight was 95.2 W package /
  91 C package during the background shader-replay load with fans at max. A
  multi-hour gaming soak at 80 W + fans 100% was not run.
- **Dynamic Boost's payoff is unmeasured.** The service is enabled and the GPU
  reports support on AC, but no workload heavy enough to pass 80 W was ever
  run, so "the GPU half of GCC Turbo is now reachable" would be a claim without
  evidence. The 105 W `power.max_limit` and the open-source vBIOS route in the
  research section are both still theory for this chassis.
- aorusctl is only physically validated upstream on an AORUS 16X ASG; the fan,
  charge and boost nodes all work here, but the custom-curve feature is inert
  on this EC (finding 4), not broken code.

## Files changed

- `/etc/modules-load.d/aorus-laptop.conf` (new, from the AUR package - autoload)
- `/etc/aorusctl/config.toml` (new; PL keys stripped from all profiles, `turbo`
  profile added, daemon curve calibrated for this chassis; original kept as
  `config.toml.bak-20261218`; final copy tracked in this repo at
  `configs/aorusctl/config.toml`)
- `/usr/local/bin/aorusctl`, `/usr/local/share/aorusctl/{probe.sh,secureboot.sh}`,
  `/usr/local/bin/aorus-probe` (new)
- `/etc/systemd/system/{aorusctld,aorusctl-web,aorusctl-profile}.service` (new;
  only `aorusctld` enabled)
- `/etc/systemd/system/nvidia-powerd.service` (was a `/dev/null` mask symlink;
  unmasked and enabled)
- `nbfc_service` (disabled; `nbfc-linux 0.4.1-1` still installed)
- package `gigabyte-laptop-wmi-dkms-git 0.2.0.r28.g0fe01a8-1`
