# Blumfeldt (Klarstein) Cosmic Beam → ESPHome smart heater

**Version 2.0** (draft, not yet tested on hardware) · [Version history](#version-history)

Turn the **non-smart** (remote-only) Blumfeldt (Klarstein) Cosmic Beam infrared heater into a local
Home Assistant thermostat with an **ESP32-C3 Super Mini** and ESPHome. No cloud, no Tuya.

What you get:

- `climate` entity in Home Assistant (Heat / Off, target temperature)
- **Power level High / Low** (Low is half power, like the original remote's HIGH/LOW button)
- Room temperature from the heater's **own NTC sensor** (no extra sensor needed)
- The heater's **original LED display keeps working** and follows Heat / Off. The ESP
  **reads U1's own relay outputs**, so it always knows what the display shows. No guessing
  and no "resync" needed.
- *(optional)* the **original remote keeps working**: ON/OFF and HIGH/LOW presses switch the
  heater in Home Assistant too
- **Estimated power and energy** sensors for the Home Assistant Energy dashboard
- Safety logic on the ESP itself: starts **Off** after every boot or power cut (but
  **remembers the last target temperature**), max 3 h continuous heating, sensor-fault
  cutoff, ESP overheat cutoff, Off if Home Assistant is unreachable for 5 min
- **Setup mode** with code capture and relay tests, so you can find out how your board
  works before the ESP switches anything
- **Reversible:** two U1 legs are cut, nothing else. Resolder them to go back to stock, see
  [Reverting the conversion](#reverting-the-conversion)

> ⚠️ **This is a mains-powered 2.4 kW heater.** You are modifying it at your own risk.
> Read the [Safety](#safety) section before you start. This guide documents one working
> conversion on one board revision. Yours may differ. Measure before you cut or solder.

> **Built a heater with version 1** (one cut, display kept in step by IR only)? Its config is
> [`cosmic-beam-v1.yaml`](cosmic-beam-v1.yaml) and keeps working. To get the version 2
> features, see [Upgrading a version 1 build](#upgrading-a-version-1-build).

---

## Contents

1. [Which heater / board this covers](#1-which-heater--board-this-covers)
2. [How the original board works](#2-how-the-original-board-works)
3. [Parts and tools](#3-parts-and-tools)
4. [Safety](#safety)
5. [Step 1: Flash the ESP32-C3 (on your desk)](#step-1-flash-the-esp32-c3-on-your-desk)
6. [Step 2: Verify the board with a multimeter](#step-2-verify-the-board-with-a-multimeter)
7. [Step 3: Setup checks, nothing cut yet](#step-3-setup-checks-nothing-cut-yet)
8. [Step 4: Cut the two U1 legs and wire the relays](#step-4-cut-the-two-u1-legs-and-wire-the-relays)
9. [Step 5: Relay tests and first heating](#step-5-relay-tests-and-first-heating)
10. [Photos of the first build (version 1)](#photos-of-the-first-build-version-1)
11. [How the ESP and U1 stay in step](#how-the-esp-and-u1-stay-in-step)
12. [Power level and energy](#power-level-and-energy)
13. [Calibrating the temperature sensor](#calibrating-the-temperature-sensor)
14. [Upgrading a version 1 build](#upgrading-a-version-1-build)
15. [Reverting the conversion](#reverting-the-conversion)
16. [Known limitations](#known-limitations)
17. [Troubleshooting](#troubleshooting)
18. [Version history](#version-history)

---

## 1. Which heater / board this covers

| Item | Value |
|---|---|
| Heater | Blumfeldt (Klarstein) Cosmic Beam, **non-smart** version (IR remote only) |
| Display / control board | Marked **`ZD-90F PCB V1.2 THC-B 2020/4/5`** (black front, green back) |
| Original controller | **U1**, 20-pin SOP chip with a sticker (`0106E1 GY-24H` on the first unit) |
| Connector to power board | **4-pin** (black, red, white, yellow) + **2-pin** (temperature sensor) |

The **smart** (Tuya) version uses a different board (`CC939-V1.1` with a TYWE3S Wi-Fi
module) and is **not** covered here. It already works locally with
[tuya-local](https://github.com/make-all/tuya-local).

If your board looks different, use the measurement steps below to map it before changing
anything.

---

## 2. How the original board works

All values below were measured on the first converted unit.

### 4-pin cable (display board ↔ power board)

| Wire | Function | Measured |
|---|---|---|
| **Black** | GND (beeps with the `VSS` pad) | — |
| **Red** | +5 V supply for the display board (beeps with the `VDD` pad) | 4.98 V |
| **White** | **Main relay**: pulled to GND by transistor **Q6** when the heater is ON | ~17 V off / **0 V on** |
| **Yellow** | **Second relay** (via **R17** 100 Ω → **Q5**), used for LOW power, see below | ~17 V off |

- The relays sit on the power board and are fed from an **unregulated ~17 V rail**
  (drops to ~12 V under relay load). **Never connect white, yellow or that rail to the ESP.**
- Main relay chain: **U1 pin → R16 (1 kΩ) → Q6 base → Q6 collector → white wire**.
- Second relay chain: **U1 pin → R15 (1 kΩ) → Q5 base → Q5 collector → R17 → yellow wire**.
- When U1 drives a pin high (5 V), its transistor pulls the wire to GND and that relay
  switches on.
- After mains power returns the original firmware always starts in **standby** (that's why
  a smart plug alone can't switch these heaters on).

### The second relay: how LOW power is made

What we know:

1. The data sheet lists **about 2283 W nominal and 1125 W minimum** for the 2400 W model:
   LOW is **half** of HIGH.
2. The first converted unit only ever switches the **white** relay, and its smart plug reads
   **2.35–2.41 kW** while heating. So **white alone = HIGH, full power**. The yellow relay
   doesn't add a second heating element.
3. So the yellow relay must take half the power away. With two relays there are two usual
   ways to do that:

| | Design | HIGH | LOW | `low_power_relays` |
|---|---|---|---|---|
| **A** | Yellow cuts out half of the element (changeover contact) or puts a diode in series, while white stays the master switch | white | **white + yellow** | `both` (default) |
| **B** | Yellow feeds a separate half-power path (through a diode or one half of the element), white is off | white | **yellow only** | `second` |

Both wrong guesses are harmless: in design A, yellow alone does nothing; in design B, white +
yellow runs at full power. **[Step 3](#step-3-setup-checks-nothing-cut-yet) tells you which
one your heater uses**: press HIGH/LOW on the remote and the ESP logs which of U1's relay
outputs are on, while a smart plug shows the watts.

> If yellow never seemed to switch during an earlier conversion, a likely reason: U1 only
> drives its relay outputs while **its own thermostat** calls for heat. If the room was
> warmer than U1's set temperature, pressing HIGH/LOW showed nothing on either wire.
> With U1's set temperature at 45 °C (Step 3) this can't hide it.

### U1's own thermostat

U1 still runs its own thermostat (set range 5–45 °C) and only drives its relay pins while
the room is colder than its set temperature. The ESP reads those pins to know whether U1 is
ON, so **U1's set temperature must be at its maximum, 45 °C**. Then "U1 heat output on" means
exactly "U1 / display is ON". Step 3 shows how to set it.

### 2-pin temperature sensor (NTC)

```
+5 V (VDD) ── NTC ──┬── to U1 analog input   ← "upper" pin, next to C5
                    ├── C5 (filter)
                    └── R10 (10 kΩ) ── GND
```

- Measured **2.0 V** at the middle point at room temperature → NTC ≈ 13–15 kΩ there.
- The sensor sticks out of the heater housing and measures **room temperature**.

### IR receiver

- 3-leg IR receiver at the opposite end of the board (OUT / GND / VCC). Find OUT with
  continuity: one leg beeps with VSS, one with VDD, the remaining one is **OUT**.
- OUT has only a **weak pull-up**: short-circuit current OUT → VSS measured **0.06 mA**,
  so an ESP32 pin can listen to it and pull it low directly.
- The remote uses NEC, **address `0xFF00`**. Known so far: power button (toggle) =
  command **`0xAD52`**. The other buttons are captured in Step 3.

### Remote buttons (from the manual)

ON/OFF, UP/DOWN (set temperature or timer after SET), **HIGH/LOW** (heat level), SWITCH
(with ON/OFF: child lock), SET, DISPLAY (screen off/on). U1 also has a 1–24 h auto-off timer
and an open-window cut-off (stops heating if the room drops 3 °C within 2 minutes).

### Display

After switching ON, the LED display shows U1's own **set temperature for ~5 s**, then the
**room temperature** from the NTC.

---

## 3. Parts and tools

| Part | Qty | Notes |
|---|---|---|
| ESP32-C3 Super Mini | 1 | Any ESP32-C3 board works; GPIOs below assume the Super Mini |
| 10 kΩ resistor | 4 | 2 × relay pull-downs (GPIO5, GPIO4), 2 × divider top (U1 legs) |
| 15 kΩ resistor | 2 | Divider bottom (U1 legs). 18 kΩ or 20 kΩ also fine |
| *(recommended)* 10 kΩ resistor | 1 | In series with the NTC wire (GPIO3), see [limitations](#known-limitations) |
| Thin silicone wire | | ~10 cm pieces |
| Multimeter | | Continuity, DC volts, DC mA |
| Soldering iron, sharp hobby knife, flux | | For cutting the two U1 legs |
| Magnifier / microscope | | U1 is a 1.27 mm-pitch SOP; it helps a lot |
| Kapton tape / heat-shrink | | Insulation |
| *(for Step 3)* smart plug with power metering | | To see HIGH / LOW watts |

**Why the dividers:** U1 runs on 5 V, so its relay pins go up to 5 V. ESP32-C3 pins are
**not 5 V tolerant**. 10 kΩ from the U1 leg to the GPIO and 15 kΩ from the GPIO to GND gives
5 V × 15 / 25 = **3.0 V**, a clean "high" for the ESP.

---

## Safety

- **Always unplug the heater** before opening it, cutting or soldering.
- **Never connect USB to the ESP while the heater is plugged into the mains.** The ESP is
  powered from the heater's 5 V rail; USB would tie two supplies together and connect your
  PC's ground to the heater electronics. Isolation of the heater's low-voltage side from
  mains was **not verified**: treat it as live.
- After installation, update the ESP **only over Wi-Fi (OTA)**.
- For live measurements: one hand, probe only the points listed, stay away from the power
  board.
- Mount the ESP away from the heating element, behind the plastic display window
  (the metal chassis blocks Wi-Fi, see [Wi-Fi inside the metal chassis](#wi-fi-inside-the-metal-chassis)).
  Keep the housing's IP44 seals intact. The config switches the heater off if the ESP chip
  goes above 90 °C.
- Don't leave the heater unattended until you've tested every safety function in Step 5.

---

## Step 1: Flash the ESP32-C3 (on your desk)

1. In Home Assistant install the **ESPHome Device Builder** app
   (Settings → Apps → App Store → ESPHome Device Builder).
2. Create a new device, board **ESP32-C3 Super Mini**.
3. Replace the generated YAML with [`cosmic-beam.yaml`](cosmic-beam.yaml) from this repo.
   Adjust the `substitutions:` block (name, friendly name). Leave the rest for now: Step 3
   fills in `low_power_relays` and the remote codes.
4. Add the secrets listed in [`secrets.yaml.example`](secrets.yaml.example) via the
   builder's **Secrets** editor. Generate your own API key (the builder creates one for a
   new device) and a hotspot password.
5. First install over USB: **Install → Manual download → Factory format**, then flash the
   `.factory.bin` at address **`0x0`**:

   ```bash
   esptool --chip esp32c3 -p <PORT> -b 460800 write-flash 0x0 <name>.factory.bin
   ```

   Windows/WSL users: pass the USB device into WSL with
   [usbipd-win](https://github.com/dorssel/usbipd-win), or use the browser flasher /
   "Plug into this computer" option of the builder.

6. Check the device appears in Home Assistant, with **Setup mode** on. Unplug USB. All later
   updates go **Install → Wirelessly**.

A newly flashed device starts in **Setup mode**: the thermostat refuses Heat, the ESP never
switches a relay or sends a remote code on its own. That makes it safe to wire up before the
cut (Step 3).

> **Re-using an ESP32-C3 from another project?** If esptool refuses `--erase-all` with
> *"Active security features detected"* and the board boot-loops after flashing, hold
> **BOOT**, replug (download mode), then run
> `esptool --chip esp32c3 -p <PORT> erase-flash --force` and flash again.

> **Wi-Fi fails with `reason='Auth Expired'`?** Common on ESP32-C3 Super Mini boards.
> The config already contains the fix: `output_power: 8.5dB`.

---

## Step 2: Verify the board with a multimeter

Before soldering anything, confirm your board matches [section 2](#2-how-the-original-board-works):

**Heater unplugged (continuity):**
- Black wire ↔ `VSS` pad beeps; red wire ↔ `VDD` pad beeps.
- White wire ↔ **Q6's single-side pad** (collector) beeps.
- Yellow wire ↔ one end of **R17**; R17's other end ↔ **Q5's** single-side pad.
- **R16** sits next to Q6: one end goes to Q6's base, the other to a **U1 pin**. Note that pin.
- **R15** sits next to Q5: one end goes to Q5's base, the other to a **U1 pin**. Note that pin.

On the first unit the R16 pin was the **6th leg from pin 1** on U1's lower row (photo 7);
the R15 pin is on the same chip, find it with continuity.

**Heater plugged in, original board connected (DC volts, black probe on VSS):**
- Red ≈ 5 V.
- White ≈ 17 V in standby, **0 V** when switched ON with the remote (room colder than U1's
  set temperature).

If white doesn't behave like this, **stop**: your board differs.

---

## Step 3: Setup checks, nothing cut yet

Here the ESP only **listens**, while U1 still runs the heater exactly as stock. This answers
three questions before you cut: how LOW power works, what the remote's codes are, and
whether U1 keeps its set temperature after a power cut.

### Wire the listen-only connections

Heater unplugged, ESP **not** on USB.

| Display board point | ESP32-C3 Super Mini | Purpose |
|---|---|---|
| `VDD` pad (+5 V) | **5V** | Power |
| `VSS` pad (GND) | **G** | Ground |
| NTC connector **upper pin** (next to C5) | **GPIO3** (via 10 kΩ, recommended) | Temperature (listen only) |
| IR receiver **OUT** leg | **GPIO6** | Send codes into U1 |
| IR receiver **OUT** leg | **GPIO7** | Listen to / capture the remote |
| **U1 leg that feeds R16** | **10 kΩ → GPIO10**, and **15 kΩ GPIO10 → G** | Read U1's heat output |
| **U1 leg that feeds R15** | **10 kΩ → GPIO1**, and **15 kΩ GPIO1 → G** | Read U1's low output |

**Solder the 10 kΩ divider resistors to the U1 legs themselves** (the upper "shoulder" of
the leg, close to the chip body), **not** to the R16/R15 pads. In Step 4 you cut each leg near
the PCB, and the tap has to stay on U1's side of the cut. A small resistor soldered straight
onto the leg also works as strain relief for the wire.

Don't connect GPIO5 or GPIO4 yet: before the cut they would fight U1.

### Run the checks

Plug the heater in. Open the device's **logs** in the ESPHome Device Builder.

1. **Capture the remote codes.** Press every button on the remote once. Each press logs a
   line like:

   ```
   Received NEC: address=0xFF00, command=0xAD52 command_repeats=1
   ```

   Note the command for **HIGH/LOW**, **SET** and **UP**, and put them in the substitutions
   (`ir_level`, `ir_set`, `ir_up`). ON/OFF should be `0xAD52`.

2. **Set U1's own set temperature to 45 °C.** Switch the heater ON with the remote, press
   **SET**, then hold or keep pressing **UP** until the display shows **45**. Wait until it
   returns to the room temperature.

3. **Find out how LOW power works.** Put the heater on a smart plug with power metering.
   Heater ON (remote). Press **HIGH/LOW** a few times and wait ~10 s after each press. The log
   shows what U1 switches:

   ```
   U1 outputs: heat=1 low=0 -> U1 heating, HIGH
   U1 outputs: heat=1 low=1 -> U1 heating, LOW
   ```

   | Log for LOW | Plug | Your heater | Set |
   |---|---|---|---|
   | `heat=1 low=1` | about half of HIGH | design **A** | `low_power_relays: both` |
   | `heat=0 low=1` | about half of HIGH | design **B** | `low_power_relays: second` |
   | `heat=1 low=0` all the time, or the heat output pulses | — | U1 makes LOW differently: open an issue with the log | — |

   Note the HIGH and LOW watts for `power_high_w` / `power_low_w`.

4. **Does U1 keep its set temperature?** Unplug the heater for 10 s, plug it in, switch it
   ON with the remote. The first number on the display (~5 s) is U1's set temperature.
   - Still **45**: nothing more to do.
   - Back to a lower value: set `u1_set_max_at_power_on: "true"` (needs `ir_set` and `ir_up`).
     The ESP then raises it again after every real power cut. You can also do it by hand
     with the **U1: set own temperature to max** button.

5. **Check the IR path.** Press **U1: send ON/OFF code** in Home Assistant: the display must
   toggle, and the log shows the ESP's own code coming back in as `Received NEC`.

Update the substitutions and install the config again (wirelessly).

---

## Step 4: Cut the two U1 legs and wire the relays

Heater unplugged, ESP **not** on USB.

```
U1 leg ──┬──✂── pad ── R16 (1 kΩ) ── Q6 base      (same for R15 / Q5)
         │            └─ GPIO5 here (GPIO4 for R15), + 10 kΩ to G
         └─ 10 kΩ → GPIO10 (GPIO1), 15 kΩ to G    (already there from Step 3)
```

1. **Cut the U1 leg that feeds R16** close to the PCB, at the foot of the leg, and bend the
   upper part up slightly so the two ends can't touch. Do the same for the **leg that feeds
   R15**. The divider resistors from Step 3 stay on the upper part.
2. **Check with continuity:** R16's U1-side pad must **no longer** beep with the U1 leg;
   R16 must still be connected to Q6. Same for R15 / Q5. Don't rely on looks: the first
   unit's cut was so clean that it is hard to see in photo 7, but continuity confirmed it.
3. Solder the relay wires:

| Display board point | ESP32-C3 Super Mini | Purpose |
|---|---|---|
| **R16, U1-side pad** | **GPIO5**, + **10 kΩ GPIO5 → G** | Main relay (white) via Q6 |
| **R15, U1-side pad** | **GPIO4**, + **10 kΩ GPIO4 → G** | Second relay (yellow) via Q5 |

The 10 kΩ pull-downs keep both relays off while the ESP boots.

> **Keep it reversible:** cut each leg cleanly at one point, so it can be soldered back to its
> pad later (see [Reverting the conversion](#reverting-the-conversion)).

Optional test: plug in, switch ON with the remote. The display shows ON and the log shows
`heat=1`, but **no relay click and no heat**: U1 is now out of the relay loop.

Insulate everything, fix the ESP behind the plastic display window, away from the element.

### Wi-Fi inside the metal chassis

The heater has a **metal chassis**, and that includes the compartment holding the control
board, the LED display and the ESP32-C3 Super Mini. Metal around the ESP shields its tiny
on-board antenna, so the **Wi-Fi signal can be weak** once the case is closed, even if it
was fine on the bench. Plan for some tuning during assembly:

- **Check the signal before closing the case.** Assemble loosely, power the heater, and
  watch the **WiFi signal** sensor in Home Assistant. Close the case and check again: around
  −70 dB or better is fine, worse than about −80 dB means dropouts.
- **Reposition the ESP.** Put the antenna end of the board (the end opposite the USB-C
  socket) as close as possible to the plastic display window or any other non-metal
  opening, and keep it off the metal walls. A few millimetres of spacing already helps.
- **Antenna tuning / external antenna.** If repositioning isn't enough, use an ESP32-C3
  board with a u.FL connector and a small external antenna routed to the plastic window,
  or (for the experienced) modify the Super Mini's antenna. Some Super Mini boards also
  work better with `output_power` raised from 8.5 dB: test a few values; too high can
  cause the "Auth Expired" resets described in Step 1.
- **Move the access point closer** or add one near the heater if the signal stays marginal.

**Measured on the first unit** (ESP32-C3 Super Mini, stock on-board antenna, no
antenna modification, `output_power: 8.5dB`, same access point and distance):

| Situation | Signal strength |
|---|---|
| On the bench, outside the heater | −58 to −63 dB |
| Installed inside the heater's metal chassis | **−70 dB**, stable and usable |

A weak signal is not dangerous: if the ESP loses Home Assistant for more than 5 minutes it
switches the heater **Off**. But frequent dropouts make the heater turn off unexpectedly.

---

## Step 5: Relay tests and first heating

1. Plug the heater in (no USB on the ESP). **Setup mode** is still on.
2. **Relay tests** (smart plug on the heater): switch **Relay test: main (white)** on →
   relay click, full power. Off again. Then your LOW pattern: for `both`, main + second; for
   `second`, second alone → about half power. Each test switches itself off after 2 minutes.
3. **Temperature:** "Heater sensor temperature" shows a plausible room value
   (see [calibration](#calibrating-the-temperature-sensor)).
4. Switch **Setup mode off**.
5. **Heat:** set mode **Heat** with a target above room temperature → relay clicks, heater
   warms, display switches **ON**. The log shows `SYNC: ... sending ON/OFF` and then
   `U1 outputs: heat=1`.
6. **Power level Low** → the heater drops to about half (plug), and if `ir_level` is set the
   display's level follows.
7. **Off:** relays click off, display goes to **standby**.
8. **Safety checks, do all of them:**
   - Restart the ESP from Home Assistant while heating → it must come back **Off** and the
     display goes to standby.
   - Unplug the heater for 5 s while heating, plug back in → **Off**, display standby.
   - Stop Home Assistant / Wi-Fi for > 5 min while heating → heater switches **Off**.
   - Warm the NTC (e.g. breath / hair dryer) past ~31.5 °C → heater forced **Off**.

---

## Photos of the first build (version 1)

These show the first unit (version 1: one cut, no U1 read-back, no second relay). The
version 2 build adds the second cut (R15 leg), the GPIO4 wire on R15 and the two dividers
on the U1 legs.

Wire colours used on the first unit:

| Wire | Display board | ESP32-C3 |
|---|---|---|
| Black | `VSS` | **G** |
| Red | `VDD` (+5 V) | **5V** |
| Blue | R16, U1-side pad | **GPIO5** |
| Green | NTC connector upper pin (next to C5) | **GPIO3** |
| Yellow | IR receiver OUT | **GPIO6** |
| Orange | IR receiver OUT | **GPIO7** |

**1. Back of the display board, all wires connected**

<img src="photos/01-board-overview.jpg" width="420" alt="Back of the ZD-90F display board with all six ESP wires soldered">

**2. ESP32-C3 Super Mini side**: black/red on G/5V, blue/yellow/orange on GPIO5/6/7,
green on GPIO3

<img src="photos/02-esp32-c3-wiring.jpg" width="420" alt="ESP32-C3 Super Mini with six wires soldered">

**3. R16 / Q6 (blue wire) and the NTC connector (green wire on the upper pin, next to C5)**.
R15 / Q5 are just left of R16 / Q6; R17 sits next to the 4-wire cable to the power board
(yellow, white, red, black) on the right

<img src="photos/03-r16-q6-ntc-and-cable.jpg" width="420" alt="Blue wire on R16, green wire on the NTC connector">

**4. IR receiver tap**: yellow (GPIO6) and orange (GPIO7) both on the receiver's OUT pad

<img src="photos/04-ir-receiver-tap.jpg" width="420" alt="Yellow and orange wires on the IR receiver OUT pad">

**5–6. U1, with the `VSS` (black) and `VDD` (red) wires**

<img src="photos/05-u1-vss.jpg" width="320" alt="U1 and the VSS pad"> <img src="photos/06-u1-vdd-r16.jpg" width="320" alt="U1, VDD pad and the blue wire to R16">

**7. The cut U1 leg that fed R16 (red arrow)**

<img src="photos/07-u1-cut-leg.jpg" width="420" alt="U1 with a red arrow marking the cut leg">

> The cut is very clean, so in this photo it is hard to see that the leg is actually
> separated, but it **is** cut. On your own board, confirm the cut with continuity, not by eye.

---

## How the ESP and U1 stay in step

The ESP switches the relays itself; U1 only runs the display (and still reads the remote).
In version 1 the ESP had to **remember** whether U1 was ON, because the power button is a
toggle. In version 2 it **reads U1's relay legs**, so it always knows:

- **U1 heat output** or **U1 low output** on → U1 is ON (that's why U1's own set temperature
  must be at 45 °C). **U1 low output** on → U1 is in LOW.
- When Home Assistant changes Heat / Off and U1 doesn't match, the ESP sends the ON/OFF code
  once and waits up to 6 s for U1's legs to confirm. Same for HIGH/LOW (if `ir_level` is set).
- Reaching the target temperature doesn't send anything: the display stays ON while the
  thermostat idles.
- If U1 doesn't follow a code, the ESP **doesn't keep trying** (that could toggle the display
  back and forth). It turns on **U1 sync problem**, logs why, and tries again at the next
  change or when you press **U1: resync**.
- After a boot the ESP reads the legs, so a restart can't leave the display inverted.

**Follow the original remote** (switch, off by default):
- **On:** a remote press is followed. Remote ON → Heat (refused if there's no valid
  temperature reading), remote OFF → Off, HIGH/LOW → Power level. U1 switching itself off
  (its timer or open-window cut-off) also turns the heater Off.
- **Off:** the remote is ignored and the ESP puts U1 back to what Home Assistant says.
- Don't use UP/DOWN on the remote: they change **U1's** set temperature, not the thermostat's.
  Below room temperature U1 stops reporting heat, which looks like OFF.

Log lines to look for:

```
U1 outputs: heat=0 low=0 -> U1 not heating
SYNC: mode=HEAT, U1 off -> sending ON/OFF
ir: sending NEC address 0xFF00 command 0xAD52
U1 outputs: heat=1 low=0 -> U1 heating, HIGH
relay: main ON
```

### Boot behaviour

After every boot or power cut the thermostat starts in **Off** (safe), with the **last target
temperature** you set (stored in flash as `saved_target`) and the last **Power level**. If
you'd rather resume heating exactly as before a power cut, set
`on_boot_restore_from: memory` instead (and remove the `climate.control` step in `on_boot`);
consider the safety implications of a heater restarting unattended.

The number shown for ~5 s after switching ON is U1's own set temperature (45), not the
thermostat's target.

---

## Power level and energy

- **Power level** (`select`, High / Low) is remembered across reboots. In Low the ESP drives
  the relays in the pattern you set in `low_power_relays`.
- The second relay only switches while the main relay is off (the ESP drops main for
  ~0.3 s, changes the second relay, then restores main), so in design A it never switches the
  heating current.
- **Power (estimated)** is `power_high_w` / `power_low_w` while the relays are on, 0 W
  otherwise. **Energy (estimated)** integrates it (kWh, `total_increasing`) and can go
  straight into the Home Assistant **Energy dashboard** as an individual device. Set both
  values to what your smart plug measured in Step 3.

---

## Calibrating the temperature sensor

The config models the NTC with **B = 3950** and **13 kΩ at 20 °C**, calibrated on the
first unit against a reference thermometer. Your sensor may differ.

1. Put a reference thermometer next to the heater's sensor for 30 min (heater Off).
2. If the ESP reads differently, note its reading. With the current calibration the ESP's
   reading tells you the sensor's resistance; set that resistance as `reference_resistance`
   at the reference temperature. Example from the first build: ESP showed 24.1 °C with
   `15 kΩ @ 21 °C` while the room was 20 °C → changed to `13 kΩ @ 20 °C`.

The sensor runs on 5 V and the ESP32-C3's ADC tops out well below that, so readings **clip at
about 32 °C**. Fine for room temperature; the config forces the heater Off above 31.5 °C.

---

## Upgrading a version 1 build

A version 1 heater already has the R16 leg cut, GPIO5 on R16, NTC and IR wired.

1. Add the R16-leg divider (10 kΩ from the **cut U1 leg** to GPIO10, 15 kΩ GPIO10 → G).
2. Add the R15-leg divider (10 kΩ → GPIO1, 15 kΩ → G) **before** cutting that leg, do the
   [Step 3](#step-3-setup-checks-nothing-cut-yet) checks (the HIGH/LOW check works as long
   as the R15 leg is still connected; with R16 already cut only yellow will click), then cut
   the R15 leg and wire GPIO4 (+ 10 kΩ to G) to R15's pad as in Step 4.
3. Flash [`cosmic-beam.yaml`](cosmic-beam.yaml) with the same `name`, so Home Assistant keeps
   the entities. It starts in **Setup mode**: switch it off after the Step 5 tests.

The `Display: resync` button and the stored display belief of version 1 are gone; the old
entities can be deleted in Home Assistant.

---

## Reverting the conversion

The conversion is reversible if you cut the two U1 legs cleanly. Nothing else on the
original board is modified: the other ESP wires are only soldered to existing pads and
listen-only points.

1. Heater unplugged. Desolder the ESP wires and the four resistors from the `VDD`, `VSS`,
   R16, R15, NTC, IR receiver points and the two U1 legs.
2. Bend each cut leg back down and solder it to its pad (add a short piece of thin wire if
   the gap is too wide).
3. Check with the multimeter: R16's and R15's U1-side pads must **beep with their U1 legs**
   again.
4. Plug the heater in and test with the original remote: ON gives a relay click and heat,
   HIGH/LOW changes the power, OFF switches it off, and the display behaves as before.

A rough cut (pads torn up, a leg broken off) is harder to undo; in that case use a short
wire from the U1 leg to the R16 / R15 pad.

---

## Known limitations

- **Not tested on hardware yet** (version 2.0 draft). The relay and read-back logic follows
  the measurements above; the Step 3 checks confirm it on your board before the ESP takes over.
- **U1's set temperature must be at 45 °C**, otherwise U1 stops reporting heat when the room
  is warmer than its setting. The ESP then raises **U1 sync problem** (the display may be
  wrong; heating itself is never affected, the ESP drives the relays).
- **GPIO3 is wired directly** to the NTC divider unless you add the 10 kΩ series resistor. If
  the two sensor wires were ever shorted, 5 V would reach GPIO3.
- **Temperature clips at ~32 °C** (see above).
- **Power and energy are estimates** from the relay state, not measured.
- **Wi-Fi range is reduced** by the heater's metal chassis; antenna placement matters
  (see [Wi-Fi inside the metal chassis](#wi-fi-inside-the-metal-chassis)).
- The heater only heats while the ESP has a valid sensor reading; by default it also switches
  Off when Home Assistant is unreachable for 5 minutes (remove the first `interval:` block if
  you want it to keep regulating on its own).

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Heat refused, log says "Setup mode is on" | Switch **Setup mode** off after Step 5. |
| Relay never clicks, ESP shows "Heating" | Measure R16's ESP-side pad: should be ~3.3 V while heating. 0 V → wrong pin / wire, or U1 still connected. |
| Heater heats regardless of the ESP | A U1 leg still connected (cut on the wrong leg), or a solder bridge on Q6 / Q5. Unplug and check with continuity. |
| **U1 sync problem** on, log "U1 does not report heating after ON" | U1's own set temperature is below the room temperature. Set it to 45 °C (Step 3), then **U1: resync**. |
| **U1 sync problem**, log "U1 still heating after OFF" | Child lock on (SWITCH + ON/OFF on the remote toggles it). |
| U1 outputs never change in the log | Divider wired to the wrong side of the cut, or to the R16/R15 pad instead of the U1 leg. Measure the leg: ~5 V while U1 heats, ~3 V on the GPIO. |
| Low power runs at full power | `low_power_relays` is `both` but your heater is design B: set `second`. |
| Low power gives no heat at all | `low_power_relays` is `second` but your heater is design A: set `both`. |
| Relay only clicks the first time | Thermostat minimum times. This config uses 5 s. |
| Temperature ~4 °C off | Recalibrate (see above). |
| ESP boot-loops right after flashing a used board | Flash encryption / old firmware: `erase-flash --force` in download mode, then flash again. |
| Wi-Fi `Auth Expired` | `output_power: 8.5dB` (already in the config). |
| Works on the bench, drops off once the case is closed | Metal chassis shielding: reposition the ESP's antenna end toward the plastic display window, see [Wi-Fi inside the metal chassis](#wi-fi-inside-the-metal-chassis). |

---

## Version history

| Version | Date | Changes |
|---|---|---|
| **2.0** (draft) | Dec 2026 | Second heater build. **Reads U1's relay legs** (10k/15k dividers on GPIO10 / GPIO1) instead of remembering the display state: no stored belief, no resync needed, a restart can't invert the display. **Low power**: second relay (yellow, Q5/R15) on GPIO4, `Power level` High/Low, `low_power_relays` for the two possible power-board designs, second relay only switched without load. **Setup mode** (new devices): listen-only, remote code capture (`dump: nec`), relay tests with auto-off. Optional **follow the original remote**. U1 set temperature to max (button, optional after power cuts). **Estimated power / energy** sensors. ESP chip temperature with 90 °C cutoff. `project` version shown in Home Assistant, restart button. Old config kept as `cosmic-beam-v1.yaml`. |
| **1.0** | Nov 2026 | First build (living-room heater). One cut (R16 leg), main relay on GPIO5, NTC on GPIO3, display kept in step by sending the power code and remembering U1's state (`Display: resync` button), safety logic (boot Off with remembered target, 3 h limit, sensor fault, HA unreachable). |

---

## License

MIT, see [LICENSE](LICENSE). No affiliation with Blumfeldt (Klarstein) / Chal-Tec. Brand names are
used only to identify the hardware.
