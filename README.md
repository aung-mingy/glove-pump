# glove-pump

ESP32-**S3** firmware that takes commands over its **native USB serial port** and drives a
pump/valve rig. Two host clients are included: a CLI and a desktop app.

This branch (`two-valves`) is for the **second-generation box**: one pump moves the air and
two solenoid valves pick the path. The PCB's three drivers kept their wiring, so the roles
moved with the hardware:

```
host  ──USB CDC-ACM──▶  ESP32-S3  ──▶  GPIO7  pump (AO3400A low-side switch)
 glove_pump.py                  ──▶  GPIO4  compression valve
 glove_pump_app.py              ──▶  GPIO5  suction valve
                                ──▶  GPIO6  glove sensor (ADC1_CH5)
```

`main` is the old two-pump box on a C3 Super Mini; this branch is a new board — ESP32-S3,
pins 4–7 — so the target, the pins and the sensor channel all moved.

## Two states

One pump, so the valve pair always has exactly one side open while it runs:

| State | GPIO7 pump | GPIO4 comp valve | GPIO5 suct valve | What it does |
|---|---|---|---|---|
| `off` | 0 | 0 | 0 | everything off, both valves shut |
| `suction` | 1 | 0 | 1 | suction valve open, pump on |
| `compression` | 1 | 1 | 0 | compression valve open, pump on |

Startup is `off`. **The two valves are never both open**, not even for microseconds — that
would short the pump's outlet back to its inlet — and the pump is stopped before either valve
moves (write_pins(): pump off, valves, pump on). Both valves closed with the pump running is
deadheaded, and only raw `set gpio` can produce it.

## Commands

Every line sent to the port gets exactly one line back:
`OK <state> gpio0=<0|1> gpio1=<0|1> gpio2=<0|1> adc=<raw> mv=<mV> r=<ohms>
hold=<target|off|stalled> err=<signed ohms>` or `ERR <reason>`, where `<state>` is `off`,
`suction`, `compression`, or `raw` for a hand-set pin combination. Case-insensitive.

| Command | Effect |
|---|---|
| `off` | all pins low |
| `suction` | pump high, suction valve open, compression valve shut |
| `compression` | pump high, compression valve open, suction valve shut |
| `toggle` | next state: off → suction → compression → off |
| `set gpio 0 high\|low` | raw pump control; the valves are left where they are |
| `set gpio 1 high\|low` | raw compression valve; opening it closes GPIO2, pump untouched |
| `set gpio 2 high\|low` | raw suction valve; opening it closes GPIO1, pump untouched |
| `hold <ohms>`, `hold 12k` | closed loop: pulse the pump to keep the sensor at that target |
| `hold off` | stop holding (any manual command does this too) |
| `status` | report state, pins, sensor and hold, change nothing |

The named states are the intended interface; the app's three big buttons use only those. Its
**Manual:** boxes are the raw route — one checkbox per line (pump, comp valve, suct valve),
each sending `set gpio 0|1|2 high|low`. The boxes display what the board reports, not what you
clicked, so the rules stay in one place: opening a valve on the board closes the other one, and
the pump is **not** touched, so the box for the valve that got closed clears itself on the
reply. `set gpio 1|2 high|low` moves one valve on its own, with no pump running — that is the
handle for checking which way each valve actually routes, since that mapping is an assumption
about the box and not something the firmware can know. Nothing is enforced in the app: the rule
lives on the board, for every client. Lowering a pin is local — which is how you reach the
`raw` combinations the states don't cover (pump with both valves shut, one valve open with the
pump off).

## Hold

`hold 12k` keeps the sensor near 12000 Ω by pulsing the pumps. `hold off` — or any manual
command — stops it.

The pump is on/off, so this is a deadband plus dwell times, not PID. `HOLD_DEADBAND_OHMS` is
1000 (the ±1 kΩ asked for), and the loop only ever pushes R toward the target one way: when a
bite overshoots, the leak brings R back by itself, so the valve pair only swaps when the error
changes sign, never per cycle. Deadband and dwell are all `#define`s at the top of
`main/glove_pump.c`:

| Knob | Default | What it's for |
|---|---|---|
| `HOLD_DEADBAND_OHMS` | 1000 | the band around the target |
| `HOLD_MIN_ON_MS` | 100 | one bite must move **less than the band** and **more than the pump's spin-up** — the knob to turn first |
| `HOLD_MIN_OFF_MS` | 200 | rest between bites: no chatter, no valve flap |
| `HOLD_MAX_ON_MS` | 400 | longest single bite, caps the overshoot |
| `HOLD_TICK_MS` | 50 | how often it reads and decides |

`err = R − target`, so a positive error means too closed and the loop runs suction. A bite
runs to `MIN_ON` even if the band is reached sooner, so **the smallest step it can take is
`MIN_ON` × the pump's flow rate**. If that step is bigger than the band, the hold can't be
tight: lower `MIN_ON` (down to the pump's spin-up), or widen the band. On the simulated plant
in the tests a 400 Ω bite against a 40 Ω/tick leak settles in the band with the pumps on
about 13 % of ticks — a fast pump means shorter bites.

It runs on the board, in its own task, not on the host: the laptop can sleep, the USB can
re-enumerate, and the glove keeps holding. The loop sets all three pins itself — a state means
a valve pair *plus* the pump, and the hold needs a known direction, so it overrides whatever
the valves were left on. Safety, because a stuck loop with a live pump is the failure that
matters:

- the sensor is unreadable (`r=-1`) → hold stops, pump off, and it says so rather than
  pumping blind;
- pumping while still outside the band and making no progress for `HOLD_STALL_MS` (15 s) →
  `hold=stalled`, pump off (blocked line, dead pump, kinked tube). Being *inside* the band
  is not a stall — that's the loop working;
- targets are limited to 1 kΩ–100 kΩ: above that, the tap sits within a few mV of the rail
  and the divider can't measure anything.

## Wiring

| Signal | Pin | Notes |
|---|---|---|
| Pump | GPIO7 | high = running (AO3400A low-side, 10 kΩ gate pull-down) |
| Compression valve | GPIO4 | high = open |
| Suction valve | GPIO5 | high = open |
| Glove sensor | GPIO6 | **ADC1_CH5** — on an S3, channel N is GPIO N+1 |
| USB D− / D+ | GPIO19 / GPIO20 | fixed; the console and flashing ride on these |

Plug the host into the USB port wired to **GPIO19/20** — on an S3 that is the USB-Serial-JTAG
peripheral, so the console needs no bridge chip. Plain USB-OTG (also on 19/20 on many modules)
is a *different* controller and does not carry this console: if the port enumerates but the
board is silent, you're on the wrong one. Host side it shows up as `/dev/ttyACM0` (CDC-ACM —
baud rate is ignored, any value works).

Two chip notes:
- GPIO4, GPIO5 and GPIO7 are plain IO on an S3. They are not strapping pins (those are GPIO0,
  GPIO3, GPIO45, GPIO46) and not USB pins, so all three are free at boot.
- GPIO6 is ADC1_CH5. ADC1 is GPIO1–GPIO10; the firmware builds with an assert that the sensor
  pin and channel move together, so a pin swap can't silently read a floating pad.

## Glove sensor

A variable resistor across a fixed 13 kΩ, tapped by the ADC:

```
3V3 ──[13 kΩ]──┬── GPIO6 (ADC1_CH5)
               │
             [R_var]        R_var ≈ 9 kΩ  glove fully open  → ~1350 mV
               │            R_var ≈ 20 kΩ glove fully closed → ~2000 mV
              GND
```

    mv = 3300 · R / (13000 + R)        R = 13000 · mv / (3300 − mv)

The firmware reports all three numbers on every reply — `adc=<raw counts> mv=<mV>
r=<ohms>` — so the chain can be checked against a multimeter at any point, and the app turns
`r` into `glove 13.1 kΩ · 37% closed (1655 mV)`. Because the taps are the only thing the app
knows about your rig, they live in `host/glove_pump_app.py` as `GLOVE_OPEN_OHMS` /
`GLOVE_CLOSED_OHMS` — measure your own ends and set them there. `r` saturates at 999999 Ω
(open circuit / no sensor) and is −1 if the ADC read itself failed.

**The sensor has to land on an ADC1 pin.** ADC1 on an S3 is GPIO1–GPIO10, and this board
uses **GPIO6 = ADC1_CH5**. The driver runs ADC1 only — `SOC_ADC_DIG_SUPPORTED_UNIT(UNIT)` is
`((UNIT == 0) ? 1 : 0)` in the S3's own `soc_caps.h` — so `adc_oneshot_new_unit()` fails with
`adc unit not supported` on ADC2, and the firmware would report `adc=-1 mv=-1 r=-1`.

To move the wire, change `PIN_SENSE` and `SENSE_CHANNEL` **together**: the build asserts
channel == pin − 1 (the S3 mapping; it was channel == pin on the C3) and that the channel is
in range. Getting it wrong silently reads a floating pad, which looks exactly like bad wiring.
Putting the sensor on a driven pin (4, 5 or 7) is worse than useless — the pad is driven
there, and `adc_oneshot_config_channel()` would disable that output and leave the line
floating — so that combination is a `_Static_assert` too.

Bring-up check, in order:
1. `glove_pump.py status` with the glove open, then closed — `mv` should land near 1350 → 2000
   and `r` near 9000 → 20000. Compare `mv` with a multimeter at the tap; they should agree
   within ~50 mV.
2. Press Suction and Compression. `r` and `mv` must **not move**. If they do, the sensor is
   sharing a pin with a pump output — move the wire.
3. `adc=-1 mv=-1 r=-1` in the reply (with the `adc unit … unavailable` warning at boot) means
   the sensor pin is not on a readable ADC unit — check it against the GPIO table above, not
   the silkscreen. `mv` frozen at 0 or 3300 means the divider isn't connected: check the 3V3
   end and the ground.

Notes:
- ADC1 is not shared with the radio, so the reading stays valid with Wi-Fi on (this build
  never starts a radio anyway).
- The reading is an average of 8 samples, and the ADC uses the chip's eFuse curve-fitting
  calibration (the scheme differs per chip — that's why the include is `adc_cali_scheme.h`
  plus a `#if ADC_CALI_SCHEME_CURVE_FITTING_SUPPORTED`). Without burnt eFuse values it falls
  back to `raw · 3300 / 4095` and says so in the boot log.
- Jittery reading? A 100 nF from the tap to GND (next to the ADC pin) is the usual fix — it
  shunts the ADC's switched-capacitor sample-and-hold charge spikes. Your divider's source
  impedance is 13 kΩ ∥ R ≈ 8 kΩ, which is fine, but wire length isn't.
- Don't reconfigure this pin as a GPIO. `adc_oneshot_config_channel()` calls
  `gpio_config_as_analog()`, which *disables* the pin's input and output drivers and leaves it
  floating — that's why there's no "scan every ADC pin" bring-up command in the firmware: it
  would silently release GPIO0/1/2 and let the pump driver inputs float.

## Build and flash

```bash
export IDF_PYTHON_ENV_PATH=~/.espressif/python_env/idf5.5_py3.10_env
source ~/.espressif/v5.5.4/esp-idf/export.sh
idf.py set-target esp32s3          # fresh clone only
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

Console config lives in `sdkconfig.defaults`: `CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y`
(GPIO19/20, no bridge chip). To use the bridged UART port instead, swap that for
`CONFIG_ESP_CONSOLE_UART_DEFAULT=y` — the firmware code is unchanged.

## Host CLI

`host/glove_pump.py` — stdlib only, no dependencies.
**[Full usage docs in host/README.md](host/README.md).** Short version:

```bash
./host/glove_pump.py suction
./host/glove_pump.py compression
./host/glove_pump.py off
./host/glove_pump.py set 1 high        # raw pin access; "set gpio 1 high" also works
./host/glove_pump.py status
./host/glove_pump.py                   # interactive; ^D to exit
./host/glove_pump.py --selftest        # no hardware needed
```

Port auto-detects from `/dev/ttyACM*` then `/dev/ttyUSB*`. It opens raw (no echo, no
CR/LF translation), drains stale/boot-log lines, then sends one command. Exit status is
0 for `OK`, 2 for a command it rejected locally, 1 for `ERR`/no reply/port problems.

## Host desktop app (tkinter)

`host/glove_pump_app.py` — one window, three buttons, one per state, plus the live pin
levels. It polls the device once a second and shows the state the pins are actually in, so
if the CLI moves the rig the window follows. Stdlib only (`tkinter`), like everything else.

```bash
python3 host/glove_pump_app.py                     # auto-detect the port
python3 host/glove_pump_app.py --port /dev/ttyACM1
```

The current state's button is filled green; the others stay clickable. Each of the three
sends that state name to the firmware and shows the reply — the button never assumes the
command worked, and an unanswered device turns into an amber "no reply" line instead of a
frozen window (0.3 s reply timeout, so a dead board can't lock the UI).

**If the board disappears** (flaky cable, USB re-enumeration, brownout), the window flags it
in red and greys the state buttons out. It searches for the board every second for
`AUTO_SEARCH_ATTEMPTS` tries (~10 s) — trying the port it last used first, since the port
number can change across a re-enumeration, then whatever is enumerated — and re-enables the
buttons when it lands. The status line says `disconnected — searching for the device…` while
that hunt is running, and drops to plain `disconnected` once it has stopped, so the window
never claims to be searching when it isn't. **Search for device** searches immediately and
restarts the automatic attempts. A board that is still open but stops answering gets one poll
of grace before the app treats it as gone, so a single slow reply doesn't drop the connection.
After a reconnect the readout shows the board's real state — if it reset on the way, that will
be `off`, all pins low.

Needs a display and `python3-tk` (`sudo apt install python3-tk` on Debian/Ubuntu — it ships
with most Python installs, including the python.org and Homebrew ones). For a headless box,
the CLI does everything except the buttons.

## Tests

```bash
gcc -Wall -Wextra -o /tmp/test_glove_pump test/test_glove_pump.c -Itest/stubs && /tmp/test_glove_pump
python3 host/glove_pump.py --selftest
python3 test/test_app_link.py        # the desktop app's reconnect logic, no display needed
```

The C test links the real `main/glove_pump.c` against stubbed GPIO, ADC and FreeRTOS, so it
exercises the production code, not a copy of it. Besides the parser, the pump/valve rules and
the sensor maths it drives `hold_next()` through its whole decision table (band, dwell,
`max_on`, crossing the target) and then runs `hold_step()` against a **simulated glove** for
20 s — a plant that responds to the pump at 400 Ω/tick and leaks 40 Ω/tick — asserting the
loop settles inside the band, that the valves are never both open during it, that the pump
never runs with both valves shut, and that a dead pump or an unreadable sensor ends with the
pins low and `hold=stalled`. It also checks the one hardware rule after **every** command path
(both named states, all three `toggle` steps, opening each valve, lowering each valve, raw
pump, uppercase, bad pin, bad level, unknown command, blank line): the valves are never both
open. Verified by mutation — a `set_pin()` that opens a valve without closing the other, a
`write_pins()` that never opens a valve, and a state table with the wrong valve pair each
abort the test. Its fake GPIO also mirrors `gpio_config()`, so it fails if the pins are configured
output-only (every readback reads 0 — that bug shipped once and was caught by the boot
selftest on hardware).

The Python selftest checks command building, that `list_ports()`/`open_port()` raise instead
of exiting (the app calls them from Tk callbacks and its reconnect loop), and the line
framing over a real pty (including that raw mode isn't mangling LF into CRLF).

`test/test_app_link.py` covers the app's non-Tk logic against fake boards on ptys, so it needs
no display: the parse/format helpers, the three status-line wordings, connecting and sending a
state, a silent-but-open port (flagged on the first poll, given up on the second), a vanished
port, the automatic search finding a board that comes back on a new port number, the search
stopping after `AUTO_SEARCH_ATTEMPTS`, no recovery without the button once it has stopped, and
the button restarting it. Five mutations of the app module were checked against it — never
giving up, a hardcoded give-up bound, a Search button that doesn't reset the counter, a
reconnect that ignores the give-up, and `searching()` always true — each fails a check.

Widget rendering ("disconnected — searching…" vs plain "disconnected", buttons greyed out) was
confirmed by running the real app under Xvfb, unplugging the board under it, and screenshotting
on both sides of the give-up.

The firmware additionally self-checks the real pins at boot: it walks the named states and
the raw pump path, verifying the pads land where the table says, then logs
`selftest PASS — off/suction/compression land on their pins`. It blips the lines for
microseconds — delete the `selftest()` call in `app_main()` if your load must not see any
blip at power-on.

## Notes

- Power-on state is `off` (all pins low).
- Lines may end in `\n` (scripts) or `\r` (terminals). The RX line-ending mode is set to
  `ESP_LINE_ENDINGS_CR` because the IDF default (CRLF) stalls the console read on a bare CR.
- **The pins are configured `GPIO_MODE_INPUT_OUTPUT`, not `GPIO_MODE_OUTPUT`.** An
  output-only pin has its input buffer disabled (`gpio_config()` → `gpio_input_disable()`),
  so `gpio_get_level()` reads back 0 for ever and the boot selftest fails. Both directions
  are enabled so `status` reports the real pad level. `test_glove_pump.c` fails if this is
  reverted.
- **The USB-Serial-JTAG driver is installed explicitly** (`usb_serial_jtag_driver_install()`
  + `usb_serial_jtag_vfs_use_driver()`), plus `fcntl(fileno(stdin), F_SETFL, 0)`. Without
  them the VFS read path polls the RX FIFO once and returns `EWOULDBLOCK`, so `fgets()`
  sees EOF immediately and the command loop exits during boot. This mirrors ESP-IDF's
  `examples/system/console/advanced`.
- 4 MB flash is configured in `sdkconfig.defaults`; otherwise the ROM warns that the image
  header says 2 MB on a 4 MB part. Editing `sdkconfig.defaults` does **not** update an
  existing `sdkconfig` — `rm -rf build sdkconfig` and re-run `idf.py set-target esp32s3`
  after changing it.
- If stdin errors or hits EOF, the firmware clears the error and retries rather than idling
  for ever, so closing the host port doesn't need a board reset.
- Neither client keeps the rig in a state of its own: the firmware is the source of truth and
  reports actual pad levels, so a UI page left open and a CLI command can't disagree.
