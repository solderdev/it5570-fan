# it5570-fan

Linux hwmon kernel module for the ITE IT5570 embedded controller on the **LattePanda Sigma**, providing fan monitoring and control where there is no native Linux driver.

This fork is **LattePanda Sigma-only**: the probe is gated on a DMI match (`LattePanda` / `LattePanda Sigma`) and refuses to bind on anything else. The upstream project this was forked from targets white-label AMD mini PCs that happen to carry the same IT5570 chip ID but run completely different EC firmware with an incompatible register layout — this driver's constants would silently do the wrong thing there. If you have one of those AMD-based mini PCs, use the [upstream project](https://github.com/passiveEndeavour/it5570-fan) instead.

The numbers below were measured with a 92mm Arctic P9 PWM fan (modded from the original fan), except in [Fan control with fan2go](#fan-control-with-fan2go), which uses a 92mm Noctua NF-A9 PWM.

## Features

- CPU fan RPM monitoring
- PWM fan speed control — manual duty, full speed, and the EC's automatic curve
- One CPU temperature sensor
- Standard hwmon sysfs interface, usable by any fan-control tool
- DKMS support — auto-rebuilds on kernel updates
- Restores automatic EC fan control on module unload, and hands control back to the EC across suspend/resume

### sensors command output

Live capture on a LattePanda Sigma, EC auto mode at idle:

```
it5570_fan-isa-0000
Adapter: ISA adapter
fan1:        2061 RPM
CPU:          +48.0 C
pwm1:             64%
```

`pwm1` shows the *last commanded* manual duty, not the auto curve's live output — see ["hwmon sysfs interface"](#hwmon-sysfs-interface) for why.

The `64%` above is an lm-sensors display quirk, not the duty: `sensors` 3.6.2 prints `pwm1` as the raw sysfs value divided by 2 (the sysfs `pwm1` at capture time was 128, i.e. 50 % EC duty; 204 displays as `102%`). Read `/sys/class/hwmon/hwmonN/pwm1` for the true hwmon 0–255 value.

## Is this driver for me?

If you ran `sensors-detect` on a Lattepanda Sigma and got this message:

```
Probing for Super-I/O at 0x4e/0x4f
Trying family `National Semiconductor/ITE'...               Yes
Found unknown chip with ID 0x5570
```

Then yes — this is the driver you need. The ITE IT5570 is an embedded controller not recognized by `sensors-detect` or the in-tree `it87` driver. There is no mainline Linux driver for this chip. This module provides the missing hwmon support.

You may also have found this page by searching for:
- `Found unknown chip with ID 0x5570`
- `ITE IT5570 Linux fan control`
- `IT5570 no driver Linux`
- `IT5570 hwmon driver`
- `IT5570E sensors-detect unknown chip`
- `LattePanda Sigma fan control Linux`
- `LattePanda Sigma fan always on Linux`

## Tested Hardware

| Device | Fan | EC firmware | Status |
|---|---|---|---|
| LattePanda Sigma | Arctic P9 PWM CO | ITE EC-V14.6, `LP-EC-WTADLC1R210-V1.02` | Tested live end-to-end on kernel 6.12: load, manual duty, 10 % floor clamp, full speed, auto restore, unload, suspend/resume, auto-curve tuning, boot persistence (modprobe.d) and curve re-apply on resume — see [Verification results](#verification-results) |

## Installation

Prerequisites: `dkms` and the headers for your kernel (Manjaro/Arch: `sudo pacman -S dkms linux-headers`).

```bash
git clone https://github.com/solderdev/it5570-fan.git
cd it5570-fan

# Register with DKMS, build and install for the running kernel,
# and enable auto-load at boot (modules-load.d):
make dkms-install
sudo modprobe it5570_fan
```

DKMS rebuilds the module automatically on every kernel update. `make dkms-remove` uninstalls everything again (module, DKMS registration, boot autoload).

For a quick one-off test without installing anything: `make insmod` builds and loads the module (`make rmmod` unloads it when done). Build artifacts go to `build/`; `make clean` removes them. Plain `make` lists all targets.

### Clang-built kernels

Kernels built with clang (e.g. CachyOS) are detected automatically from the
kernel's `.config`, both for `make all` and the DKMS build — no flags needed.
If detection fails, override manually with `make all LLVM=1`.

## Usage

### Reading sensors

```bash
sensors it5570_fan-isa-0000
```

### Manual fan control

```bash
# Switch to manual mode
echo 1 | sudo tee /sys/class/hwmon/hwmon*/pwm1_enable

# Set fan speed (0-255, where 255 = 100%)
echo 128 | sudo tee /sys/class/hwmon/hwmon*/pwm1

# Return to automatic EC control
echo 2 | sudo tee /sys/class/hwmon/hwmon*/pwm1_enable
```

### Tuning the auto curve

The EC's automatic curve (`pwm1_enable=2`, the default mode, and the fallback whenever fan2go isn't running) is tunable through four driver attributes — the same four values as the BIOS fan setup, live and scriptable. See ["The EC auto curve"](#the-ec-auto-curve-offsets-0x280x2b) for the curve model; in short: `duty/255 = start_pwm + (T − start_temp) × slope`, jumping to 255 at `full_temp`.

A `full_temp` above 100 is unreachable (the EC temperature saturates at 100 °C) and turns that jump into a cap on the curve — **but the jump is also the firmware's only thermal-emergency path, so you get the cap or the emergency full-speed net, never both.** The reference tune below chooses the cap deliberately, leaving CPU self-throttling at Tjmax as the backstop.

| Attribute | EC reg | Meaning |
|---|---|---|
| `curve_slope` | 0x28 | duty steps (/255) per °C — the raw multiplier, **not** the BIOS dropdown number |
| `curve_start_pwm` | 0x29 | duty (/255) where the curve starts; minimum 26 (10 % floor for the engaged duty) |
| `curve_start_temp` | 0x2A | °C where the fan engages (hysteresis: off again below this −5); maximum 100 — the EC temperature saturates there |
| `curve_full_temp` | 0x2B | °C for the jump to full speed; >100 = unreachable, caps the curve |
| `curve_commit` | — | write `1` = validate + apply the four values above atomically; write `0` = re-read the live EC values into them; read = `1` while unapplied edits exist |

Writes to the four value attributes are staged in the driver — nothing reaches the EC until `curve_commit`.

The commit rejects (EINVAL, nothing written) any combination where `start_pwm + (min(full_temp, 101) − 1 − start_temp) × slope > 255`: the EC stores its duty target in one byte, so an overflowing curve wraps and the fan would *slow down* as the CPU heats up. It likewise rejects `curve_start_pwm` below 26 — a 10 % floor for the curve's *engaged* duty; the firmware still parks the fan at 0 below `curve_start_temp` − 5 by design — and `curve_start_temp` above 100 (unreachable — the fan would never start). A `curve_full_temp` at or below `curve_start_temp` (even 0) is allowed: the full-speed jump then dominates and the fan simply runs at 255 from `curve_full_temp` up — loud but safe.

```bash
# find this driver's hwmon directory (several hwmon devices exist)
HW=$(dirname $(grep -l it5570_fan /sys/class/hwmon/hwmon*/name))

# inspect the live EC curve
echo 0 | sudo tee $HW/curve_commit
grep . $HW/curve_slope $HW/curve_start_pwm $HW/curve_start_temp $HW/curve_full_temp

# stage and apply a quiet curve (idle ~1000 RPM, all-core ~2150 RPM)
echo 2   | sudo tee $HW/curve_slope
echo 60  | sudo tee $HW/curve_start_pwm
echo 45  | sudo tee $HW/curve_start_temp
echo 101 | sudo tee $HW/curve_full_temp
echo 1   | sudo tee $HW/curve_commit
```

Rule of thumb for picking values: RPM ≈ 12 × duty255 + 74 for the Arctic P9 PWM, ≈ 7.9 × duty255 + 87 for the Noctua NF-A9 PWM. The driver logs every applied curve and every rejected commit or parameter set to the kernel log: `sudo dmesg | grep it5570` or `journalctl -kb -g it5570`. Note that `sensors` won't list the `curve_*` attributes — libsensors only knows standard hwmon names — so read them from sysfs as above.

**Persisting across reboots:** the BIOS rewrites the curve registers at every boot. `make dkms-install` puts a commented template at `/etc/modprobe.d/it5570_fan-curve.conf`; uncomment its `options` line (all four values required) and the driver re-applies your curve on every module load:

```
options it5570_fan curve_slope=2 curve_start_pwm=60 curve_start_temp=45 curve_full_temp=101
```

Apply new config values with:

```
sudo modprobe -r it5570_fan && sudo modprobe it5570_fan
```

Note: modprobe.d only affects `modprobe` and the boot-time autoload — `make insmod` bypasses it.

### Fan control with fan2go

The EC auto curve is a single straight line evaluated on whole degrees. At slope 3, every 1 °C step moves the duty target by 3/255 (~24 RPM), so the ordinary 1–3 °C wobble of an idle CPU turns into a slow, audible swell that repeats every few seconds. The firmware's ramp limiter (~2 duty steps/s) also needs about a minute to climb from idle to the cap. Neither can be changed through the four curve parameters.

[fan2go](https://github.com/markusressel/fan2go) fixes both from userspace while the driver stays a plain hwmon driver. The example [`fan2go.yaml`](fan2go.yaml) in this repo:

- reads the CPU package temperature from `coretemp`, which tracks load faster than the EC sensor, averaged over 5 s so short spikes don't move the fan
- uses a `staircase` curve: fixed speed plateaus from ~700 RPM at idle up to 210/255 (~1770 RPM) at 80 °C
- rises to a higher plateau immediately, but falls back only once the temperature is 4 °C below that plateau's threshold (`hysteresis.down`)
- glides between plateaus at 3 pwm per 200 ms (~120 RPM/s), so idle to the cap takes ~9 s
- never stops the fan (`neverStop`, `minPwm`) and hands control back to the EC curve when fan2go exits (`onExit: restore` → `pwm1_enable=2`)

The plateau values are tuned for a 92 mm Noctua NF-A9 PWM, not the stock fan. With a different fan, re-run the calibration (below) and re-check the idle floor and plateaus by ear.

The example is written for fan2go **0.16.0**. The fan2go README on GitHub tracks unreleased code and documents keys that 0.16.0 doesn't accept, so check `fan2go version` against it.

**Setup** (Arch/Manjaro: `fan2go` from the AUR):

```bash
sudo install -Dm644 fan2go.yaml /etc/fan2go/fan2go.yaml
sudo fan2go config validate

# First run in the foreground, with the machine idle: fan2go measures the
# fan's PWM -> RPM curve once and stores it in /var/lib/fan2go. The sweep
# runs the fan from its 10 % floor up to full speed; the driver's floor
# means the fan never stops, which fan2go handles. Ctrl+C once control starts.
sudo fan2go -c /etc/fan2go/fan2go.yaml

cat /sys/class/hwmon/hwmon*/pwm1_enable   # 2 = handed back to the EC curve

sudo systemctl enable --now fan2go
journalctl -u fan2go -f
```

**Re-calibrating** (after a fan swap): `sudo systemctl stop fan2go && sudo fan2go -c /etc/fan2go/fan2go.yaml fan --id cpu reset`, then repeat the foreground first run.

**Watching the control loop:** [fan2go-tui](https://github.com/markusressel/fan2go-tui) (AUR `fan2go-tui`) shows the live sensor, curve, and fan values. It talks to the read-only, localhost-only `api` block in the example config. Avoid `fan2go fan --id cpu speed …` and `… mode …` while the daemon runs: they write to the fan and fight the controller.

**How it interacts with the driver:**

- fan2go writes `pwm1_enable=1`, and the driver sets the duty before entering manual mode, so the fan never drops to zero when control changes hands.
- The EC stores manual duty in whole percent, so `pwm1` reads back within ±1 of what was written (100 reads 99). fan2go learns this mapping during calibration; leave `setPwmToGetPwmMap` at its default.
- On suspend the driver hands control to the EC curve; on resume it re-applies manual mode and the last duty.
- If fan2go crashes, the fan holds its last duty until systemd restarts the service (10 s). Keep a persistent EC curve configured (see above): it runs the fan whenever fan2go has exited cleanly or isn't started.
- To go back to EC-only control: `sudo systemctl disable --now fan2go`.

### Thermal safety

Manual mode (`pwm1_enable=1`) hands duty control to the host, and the EC applies **no thermal override underneath it** — this has now been established by disassembly. The mode dispatch at 0xA7F5 enters the curve block only when 0x23 = 2, so in manual mode the `T >= [0x2B]` forced-full-speed branch never executes. That branch is the firmware's *only* thermal-emergency path, and there is no fan-stall or fan-failure handling anywhere either: if the tachometer reads zero the firmware publishes 0 RPM and nothing reacts.

Treat host-side thermal management (e.g. a fan curve daemon) as load-bearing whenever you use manual mode, with CPU self-throttling at Tjmax as the last-resort backstop if you don't set one up.

The driver limits how bad a hung or crashed fan controller can get:
- Manual duty is floored at 10 % (see "hwmon sysfs interface" below) — it can never command the fan fully off.
- Fan control reverts to the EC's automatic curve when the module is unloaded, when the system suspends, and on shutdown/reboot; on resume, the manual/full state active before suspend is re-applied.

## Reverse engineering the Sigma EC

The [LattePanda Sigma](https://docs.lattepanda.com/content/sigma_edition/EC_Firmware/) (Intel Core i5-1340P) uses an ITE IT5570 EC (`sensors-detect`: "Found unknown chip with ID 0x5570" at 0x4E) with **completely different firmware** from the AMD mini PCs the upstream project targets, so its register map had to be recovered from scratch. This section documents how, against flashed EC firmware V1.02:

- The Sigma's EC firmware (`LP-EC-WTADLC1R210-V1.02.bin`, "ITE EC-V14.6", "INTEL ADL P") is derived from Intel's **Alder Lake-P RVP reference EC firmware**, with DFRobot customizations.
- The Sigma DSDT declares the EC device (`H_EC`, PNP0C09) but `_STA` returns Zero and all EC access methods are stubbed. Linux therefore never binds its ACPI EC driver (`ec_sys` exposes nothing) — raw port I/O at 0x62/0x66 is required, as this driver already does.
- The DSDT stub retains ~20 register-name constants matching Intel's published [ADL RVP EC layout](https://github.com/slimbootloader/slimbootloader/blob/master/Platform/AlderlakeBoardPkg/AcpiTables/Dsdt/EC.ASL) — but live probing showed those offsets read as zero: DFRobot's firmware customization moved the ACPI window contents, so the RVP layout does **not** apply.

### Sigma EC register map (ACPI EC space, verified live)

Reads were confirmed by sampling all 256 EC bytes at 1 Hz through an idle → 8-core load → cooldown cycle and correlating against `coretemp` (Pearson r in parentheses); writes were confirmed by a live fan-control test.

| Offset | R/W | Description |
|---|---|---|
| 0x2E/0x2F | R | CPU fan RPM, 16-bit **big-endian** (~1200 idle → ~3000 load); mirrored at 0x76/0x77 |
| 0x70 | R | CPU temperature, °C (r=+0.94 vs coretemp) — a verbatim copy of EC SRAM 0x9608, written at the top of every fan tick (`[0x0470] = [0x9608]`, 0xA7BF), so it is exactly the value the auto curve compares against and it refreshes at the fan tick rate |
| 0x96/0x97 | R | The same temperature ×10, 16-bit **little-endian** — computed as `[0x9608] * 10` (0xE96B). Despite the 0.1 °C units it carries **no extra precision**; it is the same integer °C as 0x70 |
| 0x60 | R | Slow-moving temperature, °C — board temp candidate |
| 0x23 | **R/W** | **Fan mode: 0 = off, 1 = manual, 2 = auto curve (default), 3 = full speed** |
| 0x2D | **R/W** | **Manual duty in percent (0–100), applied when mode = 1. Defaults to 0** |
| 0x28–0x2B | **R/W** | **Auto-curve parameters — the four fan settings exposed in BIOS setup:** 0x28 slope, 0x29 start duty, 0x2A start temperature, 0x2B full-speed temperature. See ["The EC auto curve"](#the-ec-auto-curve-offsets-0x280x2b) |

The EC's temperature source is the CPU's own PECI/DTS reading, computed at 0xE1A6 as `100 − DTS_margin`. It is therefore **capped at 100 °C** and lags on fast transients (EC 53 °C has been observed while `coretemp` read 84 °C mid-burst); in steady state it reads a few °C above package temperature.

Auto-curve values are provisioned by BIOS at every boot and differ between EC firmware revisions (V1.02 defaults: 0x28=3, 0x29=40, 0x2A=30, 0x2B=80), so treat them as tunables rather than constants. The firmware only ever reads them, so host writes persist until the next boot.

### The EC auto curve (offsets 0x28–0x2B)

With mode 2 selected, the routine at 0xA7AB computes a target duty from the temperature `T` at 0x9608:

```
T >= [0x2B]        ->  target = 255      # forced full speed, written directly
T >= [0x2A]        ->  target = [0x29] + (T - [0x2A]) * [0x28]
T <  [0x2A] - 5    ->  target = 0        # 5 °C hysteresis
```

The target is in units of 1/255, then scaled by the PWM period register and written to the duty register. Notes for anyone tuning these bytes:

- **0x28 is a multiplier**: duty steps out of 255 per °C. The firmware uses that byte raw, so the numbers in BIOS setup do not describe the resulting slope.
- **0x29 is in 1/255 units, not percent** (unlike the manual-duty byte 0x2D).
- The forced-full-speed branch at `T >= [0x2B]` bypasses the ramp limiter entirely. Since the temperature is capped at 100 °C, setting 0x2B above 100 disables that branch permanently rather than merely raising it.
- Between targets the duty register moves by **±1 step per tick (~2 Hz)**, so a full 0→255 sweep takes ~125 s. From a standstill the firmware instead kicks the duty straight to 0x29.
- **The target is stored as 8 bits with no clamp** (0xA852 keeps only the low byte). If `[0x29] + (T − [0x2A]) × [0x28]` exceeds 255 it wraps modulo 256 and *the fan slows down as the CPU gets hotter*. Keep `[0x29] + (100 − [0x2A]) × [0x28] <= 255`. Note BIOS itself can violate this: its own defaults with the slope dropdown at "8" reach 273 at 74 °C.

### Fan control interface (recovered from firmware disassembly)

The ACPI EC window maps to EC SRAM at **0x400** (EC offset `n` = SRAM `0x400+n`), confirmed because the firmware's `MOV DPTR,#0x04xx` sites line up exactly with the offsets found by live probing.

The fan routine at file offset **0xA7AB** dispatches on EC offset 0x23:

```asm
0a7d6:  MOV DPTR,#0x0423   ; fan mode
0a7d9:  MOVX A,@DPTR
0a7da:  JNZ  0xa7e0        ; mode 0 -> duty register = 0
0a7dc:  MOV DPTR,#0x1804   ; PWM duty hardware register
0a7df:  MOVX @DPTR,A
...
0a7e4:  XRL  A,#0x01       ; mode 1 -> manual percent
0a7e8:  MOV DPTR,#0x1841   ; PWM max/period value
0a7ed:  MOV DPTR,#0x042d   ; duty percent from host
0a7f0:  MOV R5,#0x64       ; scale = 100
0a7f2:  LCALL 0xa8bb       ; [0x1804] = [0x042d] * [0x1841] / 100
```

Crucially, the firmware **only ever reads** offsets 0x23 and 0x2D — it never writes them. They are host-input fields, so this is an intended control path rather than a side effect.

The host cannot reach 0x1841: the cmd-0x81 write handler at 0xCAF2 loads the host-supplied offset into `DPL` and hard-codes `DPH` to 0x04, confining host writes to page 0x04 (the only exceptions are two special-cased offsets, EC 0xF3 → SRAM 0x2280 and 0xF6 → 0x2281, neither anywhere near the PWM registers).

To control the fan: write the duty percent to **0x2D**, then write **1** to **0x23**. Write **2** to 0x23 to hand control back to the EC's automatic curve. Mode 3 forces 100 %.

Write 0x2D **before** switching to mode 1. It defaults to 0, so entering manual mode first would briefly stop the fan.

Fan RPM is computed by the firmware as **RPM = 2156250 / tach_counter** (routine at 0xA753, tach hardware register 0x181E/0x181F) and published to 0x2E/0x2F.

### Verification results

Live test on EC firmware V1.02: writing 0x2D=80 then 0x23=1 raised the fan from 1131 to 2481 RPM within 5 s and pulled the CPU from 51 °C to 45 °C. Restoring 0x23=2 returned control to the EC. RPM decays gradually rather than dropping instantly, matching the firmware's incremental ramp logic at 0xA880.

Mode 3 full-speed test: at 50 °C baseline, writing 0x2D=50 then 0x23=3 raised the fan from ~1264 to ~3028 RPM within 5 s, well above the 2481 RPM observed at 80 % duty in manual mode. Restoring 0x23=2 returned control to the EC; RPM decayed to 3007, confirming expected firmware ramp-down. Mode 3 verified as full speed; `pwm1_enable=0` may safely map to mode 3.

Full driver test (kernel 6.12, Manjaro): the compiled module was loaded and exercised end-to-end through sysfs. Probe reported CPU 50 °C, 2867 RPM, mode 2, and all reads tracked the EC (temp1_input in m°C, `temp1_label` = CPU, `pwm1_enable` = 2). Manual mode at `pwm1`=204 (80 %) reached 2487 RPM, matching the 2481 RPM raw-port result. Writing `pwm1`=0 clamped to the 10 % floor (readback 26) with the fan stable and spinning at ~209 RPM. `pwm1_enable`=0 (EC mode 3) reached 3028 RPM with `pwm1` reading 255; `pwm1_enable`=2 handed control back to the auto curve with the usual gradual ramp-down, and `rmmod` logged "fan control restored to auto mode".

Suspend/resume test: with manual mode at 80 % active, the system entered S3 and the resume hook re-applied the manual state — `pwm1`=204, `pwm1_enable`=1, fan back at 2478 RPM — with no driver warnings in the log. One platform caveat, unrelated to this driver: the Sigma wakes from S3 immediately (asleep for under a second, ACPI GPE 6D / PME_B0 firing with an xHCI "xHC error in resume, USBSTS 0x401" on every cycle). A control suspend with the module unloaded reproduced the instant wake exactly, so suspend-hold time is a firmware/USB issue, not an EC or driver one.

Everything above is implemented in the driver: register constants, PWM scaling (EC 0–100 % ↔ hwmon 0–255), and the `pwm1_enable` mode mapping (0/1/2 → EC modes 3/1/2) — see `it5570_fan.c` and ["hwmon sysfs interface"](#hwmon-sysfs-interface) below.

## Technical Background

### The ITE IT5570

The IT5570 is an embedded controller (EC) from ITE Tech, built around an 8051 microcontroller core. Unlike ITE's Super I/O chips (IT8613, IT8720, etc.) which have well-documented hardware monitoring registers, the IT5570 is a programmable EC whose register layout is defined entirely by its firmware. There is no public programming guide for the fan control interface — the register map was determined through reverse engineering.

The IT5570 is commonly found in budget mini PCs — besides the LattePanda Sigma, notably the white-label AMD Phoenix/Hawk Point systems the upstream project targets. These systems typically ship with no thermal management under Linux beyond the EC's built-in fan curve.

### How it works

The driver talks to the EC entirely through the ACPI EC ports (0x62/0x66), using the standard read (cmd 0x80) and write (cmd 0x81) transactions. On the Sigma this raw port I/O is mandatory, not just an implementation choice — the DSDT disables the EC device, so the kernel's own ACPI EC driver never binds (details under ["Reverse engineering the Sigma EC"](#reverse-engineering-the-sigma-ec)). The Super I/O ports (0x4E/0x4F) are used only once, at module load, to confirm the IT5570 chip ID before probing further — the Sigma has no extended-temperature SRAM sensors reachable through them the way the original AMD-based hardware did.

The registers the driver uses — fan mode 0x23, manual duty 0x2D, RPM 0x2E/0x2F, CPU temperature 0x70 — are documented in the full verified register table under ["Reverse engineering the Sigma EC"](#reverse-engineering-the-sigma-ec), along with how each field was recovered.

### Reverse engineering methodology (original AMD hardware)

This section describes how the upstream project found *its* register map — the Sigma map was recovered by a different process (firmware disassembly and live correlation against `coretemp`; see ["Reverse engineering the Sigma EC"](#reverse-engineering-the-sigma-ec)). Kept here as background on the original AMD-based board's EC (offsets 0x0E/0x0F duty, 0x22/0x23 RPM, 0x26/0xF1 temperature, plus SRAM-indirect temperature sensors), which this fork no longer targets:

1. **DSDT analysis** — The ACPI tables revealed the EC at `\_SB_.PCI0.SBRG.EC0_` with command port 0x66 and data port 0x62, but contained no fan control methods — the firmware handles everything internally.
2. **EC SRAM diffing** — Dumping the full 8KB SRAM at idle, under CPU stress, and during cooldown, then comparing the dumps to identify registers that track temperature, RPM, and duty cycle.
3. **Brute-force register probing** — Systematically writing to each ACPI EC offset and monitoring fan RPM changes to find the control register.
4. **Cross-referencing** — Comparing findings with the [ec-su_axb35](https://github.com/cmetz/ec-su_axb35-linux) driver for a similar ITE EC platform.

## hwmon sysfs interface

| Attribute | Description |
|---|---|
| `fan1_input` | Fan speed in RPM |
| `temp1_input` / `temp1_label` | CPU temperature (label: `CPU`) |
| `pwm1` | Fan duty, scaled 0–255 from the EC's native 0–100 % (`pwm1 = round(EC% * 255 / 100)`). While `pwm1_enable=2` (auto), reports the *last commanded* manual duty rather than the EC auto curve's live output — the EC exposes no readback of what the curve is currently doing. |
| `pwm1_enable` | `0` = full speed (EC mode 3) · `1` = manual (EC mode 1) · `2` = EC automatic curve (EC mode 2, default) |
| `curve_slope` / `curve_start_pwm` / `curve_start_temp` / `curve_full_temp` | Staged EC auto-curve parameters (EC 0x28–0x2B) — see [Tuning the auto curve](#tuning-the-auto-curve) |
| `curve_commit` | Write `1` = validate + apply the staged curve, `0` = re-read it from the EC; reads back `1` while staged ≠ applied |

**10 % manual-duty floor:** the driver clamps every manual-mode duty write to a 10–100 % range — deliberately deviating from the hwmon convention that `pwm1 = 0` means "fan off". Writing `pwm1 = 0` does **not** stop the fan: it lands at the 10 % floor like every other value below 26, so `pwm1` values 0–25 are accepted but round-trip up to 26 on readback (`round(10% * 255 / 100) = 26`). Consequences for tooling: a fan-curve app with a 0 % point keeps the fan spinning at 10 % duty there, and `pwmconfig` will find the fan never fully stops and record `MINPWM` around 26 instead of 0 — that's the floor working as intended, not a bug.

## Contributing

If you have a LattePanda Sigma (or another LattePanda model carrying an ITE IT5570 EC), please test this driver and report your results by opening an issue with:
- Your device model and EC firmware version
- `sudo dmidecode -t system` output
- `sensors` output with the module loaded
- Whether fan control works correctly

If you have one of the AMD-based mini PCs instead, test and report against the [upstream project](https://github.com/passiveEndeavour/it5570-fan) — this fork is not for your hardware.

## License

GPL-2.0 — see the [SPDX identifier](https://spdx.org/licenses/GPL-2.0-only.html) in the source.

---

*This driver and its documentation were created with AI support (Claude Code): EC firmware reverse engineering, the port from the upstream driver, and live verification were done in collaboration with the tool, with all fan-control experiments and results validated on real hardware.*
