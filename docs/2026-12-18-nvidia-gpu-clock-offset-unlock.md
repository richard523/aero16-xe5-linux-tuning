# Yes, the NVIDIA GPU can be boosted - just not by power. NV-CONTROL clock offset via an X display

Date: 2026-12-18 (01:05 session; session-display fix added later the same day)
System: AERO 16 XE5, i7-12700H, RTX 3070 Ti Laptop, driver 620.85.02 (open
kernel modules), BIOS FB09, on AC, niri session.

> **Current implementation:** the service now uses the existing session display
> through `nvidia-oc-session`; it does not start a second Xorg. The original
> headless server caused a niri DRM pause/GDM sign-out. See
> [`2026-12-18-nvidia-oc-session-display-fix.md`](2026-12-18-nvidia-oc-session-display-fix.md)
> for the root cause, failed Xorg flags, current units, and verification. The
> headless configuration below is retained only as history and an explicit
> legacy fallback.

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

## Current control channel: the existing session display

NV-CONTROL is still an X extension, but a second X server is not required on
this machine. The existing niri session's Xwayland display `:0` exposes the
NVIDIA NV-CONTROL target. Unprivileged writes are denied; a root write through
that display is accepted. `nvidia-oc-session` discovers an active user-owned
NVIDIA display, temporarily authorizes root with `xhost`, writes and reads back
both offsets, then revokes root's authorization. It uses `flock` to serialize
writers and never starts Xorg.

`nvidia-oc.service` is now an oneshot which runs that helper with a 120-second
wait for a display and `--ac-only`. A battery boot skips the offset; the
`aero-turbo-power.service` AC-event handler stops both Turbo units on unplug and
restarts enabled units on AC return. `aero-turbo.service` is deliberately
independent of the GPU unit, so CPU/fan Turbo cannot be delayed by GPU/display
initialization. The old headless Xorg configuration is only an explicit
`--headless`/`AERO_ALLOW_HEADLESS=1` fallback. See the [session-display fix note](2026-12-18-nvidia-oc-session-display-fix.md)
for the tested commands and the no-login boot limitation.

## Original headless implementation (historical; superseded)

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
sudo nvidia-oc off                   # offsets to 0; stops the boot service for this session
sudo nvidia-oc set --core 150 --mem 0 # apply through the session without changing service state
nvidia-oc status                     # offset, current/table clock, power, temp
```

Wired into Turbo so one command still does everything:

```sh
sudo aero-turbo on     # fans 100%, PL 80/115, perf governor/EPP, EC boost 2,
                       # GPU +150 MHz -> max SM 1785 MHz
sudo aero-turbo off    # AC: leaves GPU baseline; battery: clears GPU and disables both units
```

Override the offset for a manual Turbo call with `sudo GPU_OC_MHZ=200 aero-turbo on`.
The boot value is owned by `/etc/nvidia-oc.conf`, not by that one-shot override.
On battery, nonzero requests are refused unless `sudo aero-turbo on --battery`
or `sudo nvidia-oc on --battery` is explicit. Automatic AC events otherwise
clear the offset on unplug and restore it on AC return.

The original headless version was verified end to end. The current session
version was also tested through service restarts and manual `nvidia-oc`
`off`/`on`/`set`: off returned the table to 1635 MHz and on restored 1785 MHz.
On AC, manual `aero-turbo off` deliberately left the baseline at 1785 MHz.
Simulated battery unplug cleared it to 1635 MHz and AC return restored 1785 MHz.
These paths kept the same niri session and left no Xorg process or root xhost
authorization. See
the [verification table](2026-12-18-nvidia-oc-session-display-fix.md#verification-performed).

## Honest limits and risks

- **The 80 W is still 80 W.** This raises clocks, not power. In a workload that
  already saturates the power budget, a higher clock table mostly buys efficiency
  (more work per watt up to the cap) - it cannot exceed the cap.
- **Stability is unproven.** +200 MHz held for ~20 s of glmark2 with no Xid and
  no faults, and a second run at 1080p sat at 1635 despite the same offset - so
  the clock actually reached varies with the workload and I have not shown a
  long-run stable configuration. This GPU has an Xid-109 CTX-SWITCH-TIMEOUT
  history on this box; treat any offset as an experiment, not a default.
- **Persistence: AC baseline, now session-based.** `nvidia-oc.service` (enabled,
  `WantedBy=graphical.target`) is a oneshot which applies `/etc/nvidia-oc.conf`
  (`GPU_OC_CORE=150` on the source machine) through
  `nvidia-oc-session --ac-only`; `ExecStop` writes zero. It waits up to 120
  seconds for an active user-owned NVIDIA display and never starts Xorg. A
  battery boot skips the offset. The AC-event power handler stops both units on
  unplug without disabling them and restarts enabled units on AC return.
  Service restart, simulated power-transition, and manual clear/restore tests
  passed; a real reboot after this redesign has not yet been performed. The
  earlier reboot verified the previous headless unit, not this replacement. To
  change or drop the offset, edit `/etc/nvidia-oc.conf` or use
  `sudo nvidia-oc off` for this session.
- **Turbo boot persistence is enabled on the source machine.**
  `aero-turbo.service` applies the CPU/fan preset independently of the GPU
  service. On AC, manual `aero-turbo off` leaves the GPU baseline alone.
  Automatic battery stops preserve both units' enablement for AC restoration;
  explicit manual battery-off clears the GPU and disables both units. See the
  [Turbo note](2026-12-18-gcc-turbo-equivalent-cpu-gpu-boost.md).
- **The memory offset looks inverted.** `+500` on
  `GPUMemoryTransferRateOffsetAllPerformanceLevels` moved the reported memory
  clock from 6001 to **5501** MHz, i.e. exactly -500. Sign convention unexplained,
  so it is forced to 0 in the tool and left alone.
- **No second X server is running in the current design.** The old headless
  server's initial probe enumerated both NVIDIA and Intel DRM cards and was
  immediately followed by niri `Page flip commit failed ... Permission denied`,
  a roughly six-second pause, and a GDM greeter. `AutoAddGPU=false` and
  `AutoBindGPU=false` did not prevent that initial probe and were reverted.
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

- `/usr/local/bin/nvidia-oc-session` (current: existing-session NV-CONTROL helper)
- `/usr/local/bin/nvidia-oc` (compatibility wrapper: `on` / `off` / `set` / `status`)
- `/usr/local/bin/aero-turbo` (CPU/fan Turbo; manual GPU offset through the helper)
- `/etc/systemd/system/nvidia-oc.service` (current: independent session-based oneshot)
- `/etc/systemd/system/aero-turbo.service` (current: no dependency on the GPU service)
- `/etc/nvidia-oc.conf` (boot offset defaults)
- `/etc/X11/nvidia-oc.conf` (legacy explicit-headless fallback only)
- `2026-12-18-nvidia-oc-session-display-fix.md` (incident, fix, and verification)
