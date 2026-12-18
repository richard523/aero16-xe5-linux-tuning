# NVIDIA clock offset without a second Xorg: the niri sign-out fix

Date: 2026-12-18
System: AERO 16 XE5, i7-12700H, RTX 3070 Ti Laptop, niri on Wayland.

This note supersedes the headless-Xorg service design in
`2026-12-18-nvidia-gpu-clock-offset-unlock.md`. The clock offset itself is
unchanged: +150 MHz still moves the reported SM ceiling from 1635 to 1785 MHz.
What changed is the control channel.

## Symptom and root cause

Starting `aero-turbo.service` could pause the graphical session for about six
seconds and return to the GDM greeter. The old `nvidia-oc.service` started a
second, headless `Xorg :2` with `/etc/X11/nvidia-oc.conf`.

The initial Xorg probe enumerated both `/dev/dri/card0` (NVIDIA) and
`/dev/dri/card1` (Intel). Immediately afterward niri logged `Page flip commit
failed ... Permission denied`, paused its session, and GDM presented a greeter.
The problem was the second X server's initial DRM probe, not the CPU/fan Turbo
commands or the NVIDIA offset write.

`AutoAddGPU=false` and `AutoBindGPU=false` were tested in the Xorg configuration
and did **not** prevent the probe. Xorg performs this initial enumeration before
any screen exists; those options only affect later GPU-screen handling. Both
edits were reverted. Do not retry that patch as a fix.

## Current design

`/usr/local/bin/nvidia-oc-session` uses an existing active, user-owned display
that already exposes the NVIDIA NV-CONTROL target (`:0` on the source machine).
It:

1. finds the display through `loginctl` and the X socket ownership;
2. serializes writers with `flock`;
3. temporarily runs `xhost +SI:localuser:root` as the session user;
4. writes the core and memory offsets as root with an empty Xauthority file;
5. reads both attributes back; and
6. always revokes the temporary root authorization and removes the temporary
   file.

The proven operation is equivalent to:

```bash
xhost +SI:localuser:root
sudo env -u LD_LIBRARY_PATH HOME=/root DISPLAY=:0 XAUTHORITY=/tmp/aero-empty-xauth \
  nvidia-settings -c :0 \
  -a GPUGraphicsClockOffsetAllPerformanceLevels=150 \
  -a GPUMemoryTransferRateOffsetAllPerformanceLevels=0
xhost -SI:localuser:root
```

The helper wraps that sequence with display discovery, validation, locking, and
cleanup; the empty Xauthority file is created securely at runtime rather than
stored at the fixed path shown above.

`nvidia-oc.service` is now a `Type=oneshot` unit with `RemainAfterExit=yes`.
Its `ExecStart` runs `nvidia-oc-session set --wait 120 --ac-only`; its `ExecStop`
writes zero offsets. It never starts Xorg. `aero-turbo.service` no longer has
`After=`/`Wants=` on `nvidia-oc.service`, so CPU and fan Turbo do not wait for
GPU/display initialization. On AC the GPU offset is a separate boot baseline.
On battery, the AC-only boot request is skipped and `aero-turbo-power.service`
stops both units on unplug, then restarts enabled units on AC return. Nonzero
manual GPU requests are refused on battery unless `--battery` is explicit.

The old `/etc/X11/nvidia-oc.conf` and `nvidia-oc --headless` path are retained
only as an explicit legacy fallback. They are not used by the redesigned
service. `AERO_ALLOW_HEADLESS=1` is likewise an explicit escape hatch, not a
recommended niri configuration.

## Verification performed

All of these tests kept the same niri process and the same login session. No
new niri `Page flip`, `pausing session`, or DRM permission errors appeared, no
`Xorg` process was left running, and `xhost` showed no root entry afterward.

| Test | Result |
|---|---|
| Start/restart redesigned `nvidia-oc.service` | active; offset 150; maximum SM 1785 MHz |
| Restart `aero-turbo.service` independently | active; CPU/fan Turbo still applied |
| `sudo nvidia-oc off` | service inactive; maximum SM returned to 1635 MHz |
| `sudo nvidia-oc on --core 150 --mem 0` | service active again; maximum SM 1785 MHz |
| `sudo nvidia-oc set --core 150 --mem 0` | session helper applied and read back both offsets |
| Restart active `nvidia-oc.service` | offset restored; no session disruption |
| Exact manual `sudo aero-turbo off` on AC | fan/power policy restored, EC boost 0, boot Turbo disabled; the independent GPU baseline deliberately stayed at 1785 MHz |
| Manual `sudo aero-turbo on` | fans full, PL1/PL2 80/115 W, performance governor/EPP, EC boost 2, GPU 1785 MHz |
| Simulated unplug through `aero-turbo-power` | both units inactive but still enabled; fan daemon active, EC boost 0, GPU table 1635 MHz |
| Simulated AC return | enabled units restarted; GPU 1785 MHz, EC boost 2, PL1/PL2 80/115 W, fan duty 229 |
| Manual `--battery` override | Turbo and GPU offset applied on mocked battery; a battery event left them unchanged; AC removed the override |
| Manual battery-off | override removed, GPU table 1635 MHz, and both boot units disabled; normal AC state restored afterward |
| Final state | both units active and enabled on AC; temporary root X authorization absent |

The AC-transition tests used mocked AC input with real systemd stop/restart
jobs, not a physical unplug/replug. Battery startup refusal and the manual
override were tested separately with the same bounded input override.

The final Turbo readback also showed both RAPL domains at PL1 80 W / PL2 115 W,
`no_turbo=0`, `max_perf_pct=100`, fan mode 5 with duty 229, and `gpu_boost=2`.

A real reboot has **not** been performed since this session-display redesign.
The units are enabled and service-restart/manual-path testing passed, but boot
ordering still deserves a separate reboot test.

## Boot limitation to know

NV-CONTROL still requires an X display. This design waits up to 120 seconds for
an active user-owned NVIDIA-capable display. If nobody logs in within that
window, the oneshot can fail and the offset is not applied; it does not fall
back to probing a second Xorg automatically. This is intentional: silently
starting the old server would reintroduce the niri disruption. On a system
without automatic login, add a login-session trigger or apply the helper after
login rather than re-enabling the headless unit.

## Files

- `/usr/local/bin/nvidia-oc-session` — session display discovery and safe root write.
- `/usr/local/bin/nvidia-oc` — compatibility wrapper; normal commands use the helper.
- `/usr/local/bin/aero-turbo` — CPU/fan Turbo plus manual session-based GPU offset and battery override.
- `/usr/local/bin/aero-turbo-power` and `/etc/systemd/system/aero-turbo-power.service` — automatic AC/battery transitions.
- `/etc/udev/rules.d/99-z-aero-turbo-power.rules` — Mains event trigger.
- `/etc/systemd/system/nvidia-oc.service` — independent AC-only oneshot boot baseline.
- `/etc/systemd/system/aero-turbo.service` — CPU/fan Turbo without a GPU-service dependency.
- `/etc/nvidia-oc.conf` — `GPU_OC_CORE=150`, `GPU_OC_MEM=0` on the source machine.
- `/etc/X11/nvidia-oc.conf` — legacy explicit-headless fallback only.
