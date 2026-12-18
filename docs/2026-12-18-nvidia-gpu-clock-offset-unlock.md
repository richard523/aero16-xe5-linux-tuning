# Yes, the NVIDIA GPU can be boosted - just not by power. NV-CONTROL clock offset via a headless Coolbits X server

Date: 2026-12-18 (01:05 session)
System: AERO 16 XE5, i7-12700H, RTX 3070 Ti Laptop, driver 620.85.02 (open
kernel modules), BIOS FB09, on AC, niri session.

This corrects the conclusion in [`2026-12-18-gcc-turbo-equivalent-cpu-gpu-boost.md`](2026-12-18-gcc-turbo-equivalent-cpu-gpu-boost.md)
("GPU has no clock headroom"). That was true for `nvidia-smi`, and wrong for the
driver as a whole.

## The answer in one line

The **power** cap cannot be moved (80 W base / 105 W Dynamic Boost, vBIOS
refusal). But the **clock ceiling can be raised**, because NV-CONTROL still
takes clock offsets on this GPU - it just needs an X server that owns the
card with `Option "Coolbits" "28"`, and **root** to write.

## What was tried, in order, and what each said

1. `nvidia-smi boost-slider --list` - the driver's own Dynamic Boost slider
   control: **"No supported devices found"** on this GPU.
2. `nvidia-smi -lgc` / `-rgc` - works, but only caps; it cannot exceed
   `clocks.max.sm`.
3. `nvidia-smi -ac` (applications clocks) - **deprecated** in 620.x:
   "Requested functionality has been deprecated".
4. `nvidia-settings` against the session's X displays - the attribute is
   queryable and advertises a range of **-1000 to +1000 MHz**, but a write as
   the normal user returns "The current user does not have permission for
   operation", with Coolbits parsed and applied by the driver (confirmed in
   `/var/log/Xorg.2.log`: `(**) NVIDIA(0): Option "Coolbits" "28"`).
5. The same write **as root** - accepted:
   `Attribute 'GPUGraphicsClockOffsetAllPerformanceLevels' assigned value 50.`

So the obstacle was privilege, not hardware.

## Evidence that it actually boosts

| Setting | `clocks.max.sm` (table) | SM clock under load | Power |
|---|---|---|---|
| stock | 1635 MHz | 1635 MHz | 42-58 W |
| +150 MHz offset | **1785 MHz** | - | - |
| +200 MHz offset | 1835 MHz | **1830 MHz** | 45-58 W |

The `clocks.max.sm` change is the clean proof: it is readable with plain
`nvidia-smi` and moves with the offset, so the effect is verifiable with no
load at all. The 1830 MHz figure was measured on a glmark2 load, i.e. +12% over
the stock ceiling at essentially the same power.

## How it works, and why the X server is needed

NV-CONTROL is an X extension. There is no NVML equivalent for clock offsets, so
the driver will only accept them through an X server that owns the NVIDIA
screen. niri is a Wayland compositor using the GPU directly; XWayland does not
own it with Coolbits. So the tool starts a **headless Xorg** as a control
channel only:

```
Section "Device"
    Identifier "nv"
    Driver "nvidia"
    BusID "PCI:1:0:0"
    Option "Coolbits" "28"
    Option "AllowEmptyInitialConfiguration" "true"
    Option "UseDisplayDevice" "none"     # no scanout: it must not touch the session
EndSection
```

Kept at `/etc/X11/nvidia-oc.conf`. The offset lives in the driver **while that
X server lives**. Without a service, killing the server clears the offset;
`nvidia-oc.service` later added boot persistence by keeping the control server
alive. No vBIOS or other persistent GPU firmware image is written.

## Tooling

`/usr/local/bin/nvidia-oc` (tracked at `configs/bin/nvidia-oc`):

```sh
sudo nvidia-oc on                    # +150 MHz core (default)
sudo nvidia-oc on --core 200         # more, at your own risk
sudo nvidia-oc off                   # offsets to 0, control server stopped
nvidia-oc status                     # offset, current/table clock, power, temp
```

Wired into Turbo so one command still does everything:

```sh
sudo aero-turbo on     # fans 100%, PL 80/115, perf governor/EPP, EC boost 2,
                       # GPU +150 MHz -> max SM 1785 MHz
sudo aero-turbo off    # fans/power/boost back; leaves the boot GPU baseline intact
```

Override the offset for Turbo with `GPU_OC_MHZ=200 sudo aero-turbo on`.

The initial session-only version was verified end to end: `on` -> `max_sm=1785`,
offset `150`, `fan_custom_speed=229`, `gpu_boost=2`; `off` -> `max_sm=1635`,
**0 leftover Xorg**, `aorusctld` active, `gpu_boost=0`. After boot persistence
was added, `aero-turbo off` deliberately leaves the baseline offset alone; use
`sudo nvidia-oc off` to remove it explicitly.

## Honest limits and risks

- **The 80 W is still 80 W.** This raises clocks, not power. In a workload that
  already saturates the power budget, a higher clock table mostly buys efficiency
  (more work per watt up to the cap) - it cannot exceed the cap.
- **Stability is unproven.** +200 MHz held for ~20 s of glmark2 with no Xid and
  no faults, and a second run at 1080p sat at 1635 despite the same offset - so
  the clock actually reached varies with the workload and I have not shown a
  long-run stable configuration. This GPU has an Xid-109 CTX-SWITCH-TIMEOUT
  history on this box; treat any offset as an experiment, not a default.
- **Persistence: added on request (01:05), as a baseline rather than part of
  Turbo.** `nvidia-oc.service` (enabled, `WantedBy=graphical.target`) runs Xorg in
  the foreground so systemd supervises it, and applies the offset from
  `/etc/nvidia-oc.conf` (`GPU_OC_CORE=150`) via `ExecStartPost`. Verified by
  `systemctl restart nvidia-oc.service` (boot-like): `clocks.max.sm` back to 1785
  with offset 150. The offset is cleared by `ExecStop`, which runs while the
  server is still alive - `ExecStopPost` would be too late, and this was proven
  the hard way (see below). To change or drop it: edit `/etc/nvidia-oc.conf`,
  or `sudo nvidia-oc off` for this session.
- **Turbo boot persistence was added later.** `aero-turbo.service` is enabled
  on the source machine and was verified active after reboot. The GPU offset is
  a separate baseline; see the [Turbo note](2026-12-18-gcc-turbo-equivalent-cpu-gpu-boost.md).
- **The memory offset looks inverted.** `+500` on
  `GPUMemoryTransferRateOffsetAllPerformanceLevels` moved the reported memory
  clock from 6001 to **5501** MHz, i.e. exactly -500. Sign convention unexplained,
  so it is forced to 0 in the tool and left alone.
- **A second X server is running while an offset is active** (~30-60 MB RSS, one
  extra DRM handle). It coexisted with niri throughout, with no display
  disturbance observed on the desktop displays.
- **Bugs found in my own tooling, all fixed:**
  - `nvidia-settings` exits 0 even when it cannot open the display, so "is the
    control server up?" answered *up* for a dead server. It now checks the process.
  - Stopping the service left the offset **still applied in the driver** even
    though the X server that owned it was gone (`max_sm` stayed 1785 with the
    unit inactive). Fixed with an `ExecStop` that writes 0 while the server is
    still alive; `ExecStopPost` cannot, the server is already dead.
  - `aero-turbo off` used `systemctl start aorusctld`. `aorusctl reset` rewrites
    the fan mode and makes an already-running daemon stand down, so `start` on a
    live unit was a no-op and left the fans unwatched (observed: daemon
    `inactive` after `off`). Now `systemctl restart`.
  - My own rapid start/stop cycles tripped `StartLimitBurst` and left the unit
    failed with `start-limit-hit`; burst raised to 5. The unit itself was never
    at fault - it started and stopped cleanly through every cycle.
- The power escape hatch is still the in-memory vBIOS route documented in
  [`2026-12-18-aorusctl-gigabyte-gcc-replacement.md`](2026-12-18-aorusctl-gigabyte-gcc-replacement.md):
  raising **Notebook base TGP / Board power ceiling / boot default** together is
  the only thing that would move the 80 W wall.

## Files

- `/etc/X11/nvidia-oc.conf` (new: headless Coolbits control server)
- `/usr/local/bin/nvidia-oc` (new: `on` / `off` / `status`)
- `/usr/local/bin/aero-turbo` (now applies/clears the offset too)
