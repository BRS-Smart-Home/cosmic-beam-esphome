# Blumfeldt Cosmic Beam 2400 W (manual, non-smart) → full smart heater with ESPHome

**Version 2.5** · running on two heaters · [Version history](#version-history)

Convert the **manual, non-smart** (remote-only) Blumfeldt Cosmic Beam **2400 W** ceiling/wall
infrared heater (item **10031977**) into a **full smart device**: a local Home Assistant
thermostat with an **ESP32-C3 Super Mini** and ESPHome. No cloud, no Tuya.

What you get:

- `climate` entity in Home Assistant (Heat / Off, target temperature)
- **Presets Boost / Eco** on the heater card: Boost = full power, Eco = half power on
  average, made by pulsing the heater's only relay (see
  [Power level and energy](#power-level-and-energy))
- Room temperature from the heater's **own NTC sensor** (no extra sensor needed)
- The heater's **original LED display keeps working** and follows Heat / Off. The ESP
  **reads U1's own relay outputs**, so it always knows what the display shows. No guessing
  and no "resync" needed.
- **Display animation** switch on the device card, and **auto off** a set time after the
  heater switches on (default 20 s), e.g. for a bedroom
- *(optional)* the **original remote keeps working**: ON/OFF presses switch the heater in
  Home Assistant too, and the heater still **beeps** like the original
- **Estimated power and energy** sensors for the Home Assistant Energy dashboard
- Safety logic on the ESP itself: starts **Off** after every boot or power cut (but
  **remembers the last target temperature**), max 3 h continuous heating, sensor-fault
  cutoff, ESP overheat cutoff, Off if Home Assistant is unreachable for 5 min
- **Setup mode** with code capture and a relay test, so you can check your board before
  the ESP switches anything
- **Reversible:** one U1 leg is cut, nothing else. Resolder it to go back to stock, see
  [Reverting the conversion](#reverting-the-conversion)

> ⚠️ **This is a mains-powered 2.4 kW heater.** You are modifying it at your own risk.
> Read the [Safety](#safety) section before you start. This guide documents one working
> conversion on one board revision. Yours may differ. Measure before you cut or solder.

> **Built a heater with version 1** (display kept in step by IR only)? Its config is
> [`cosmic-beam-v1.yaml`](cosmic-beam-v1.yaml) and keeps working. Version 2 only adds one
> divider (two resistors), see [Upgrading a version 1 build](#upgrading-a-version-1-build).

## At a glance: what the conversion involves

| | |
|---|---|
| **Heater** | Blumfeldt Cosmic Beam 2400 W, non-smart (item 10031977, display board `ZD-90F`) |
| **Added** | ESP32-C3 Super Mini (~€3) + a divider: 470 Ω + 910 Ω, **or** three equal resistors (e.g. 3 × 910 Ω) |
| **Modified** | **One** U1 leg cut (the one feeding R16). Everything else is soldered onto existing pads |
| **Wires** | 5V, GND, relay (GPIO5), U1 read-back (GPIO10), NTC (GPIO3), IR line (GPIO6 + GPIO7) |
| **In Home Assistant** | Thermostat with **Boost / Eco** presets, display that follows Heat/Off, **display animation on/off + auto off**, estimated power/energy, setup and test tools |
| **Kept from stock** | Display, beeper, own temperature sensor, the remote (optional) |
| **Not possible** | Steady half power: the power board has one on/off relay (Eco pulses it) |

**Remote codes** (NEC, address `0xFF00`), handy for any IR blaster too:

| Button | Command |
|---|---|
| ON/OFF | `0xAD52` |
| Eco (on this model: display animation on/off) | `0xB649` |
| UP or DOWN (repeats while held) | `0xBB44` |
| other buttons seen | `0xBE41`, `0xBF40` |

---

## Contents

1. [Which heater / board this covers](#1-which-heater--board-this-covers)
2. [How the original board works](#2-how-the-original-board-works)
3. [Parts and tools](#3-parts-and-tools)
4. [Safety](#safety)
5. [Step 1: Flash the ESP32-C3 (on your desk)](#step-1-flash-the-esp32-c3-on-your-desk)
6. [Step 2: Verify the board with a multimeter](#step-2-verify-the-board-with-a-multimeter)
7. [Step 3: Setup checks, nothing cut yet](#step-3-setup-checks-nothing-cut-yet)
8. [Step 4: Cut the U1 leg and wire the relay](#step-4-cut-the-u1-leg-and-wire-the-relay)
9. [Step 5: Relay test and first heating](#step-5-relay-test-and-first-heating)
10. [Photos](#photos)
11. [How the ESP and U1 stay in step](#how-the-esp-and-u1-stay-in-step)
12. [Display animation](#display-animation)
13. [Power level and energy](#power-level-and-energy)
14. [Calibrating the temperature sensor](#calibrating-the-temperature-sensor)
15. [Upgrading a version 1 build](#upgrading-a-version-1-build)
16. [Reverting the conversion](#reverting-the-conversion)
17. [Known limitations](#known-limitations)
18. [Troubleshooting](#troubleshooting)
19. [Version history](#version-history)

---

## 1. Which heater / board this covers

| Item | Value |
|---|---|
| Heater | Blumfeldt (Klarstein / Chal-Tec) **Cosmic Beam, "Ceiling Infrared Heater Black 2400W"**, item **10031977**, 220–240 V 50/60 Hz, rated 2400 W. **Non-smart** version: IR remote only, the remote's Eco button only stops the display animation |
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
| **Yellow** | **Buzzer** on the power board (via **R17** 100 Ω → **Q5**) | ~17 V off |

- The relays sit on the power board and are fed from an **unregulated ~17 V rail**
  (drops to ~12 V under relay load). **Never connect white, yellow or that rail to the ESP.**
- Relay chain: **U1 pin → R16 (1 kΩ) → Q6 base → Q6 collector → white wire**.
- Buzzer chain: **U1 pin → R15 (1 kΩ) → Q5 base → Q5 collector → R17 → yellow wire**.
  This one is left untouched: U1 keeps beeping.
- When U1 drives a pin high (5 V), its transistor pulls the wire to GND and the relay (or
  the buzzer) switches on.
- After mains power returns the original firmware always starts in **standby** (that's why
  a smart plug alone can't switch these heaters on).

### The power board: one relay, so no hardware Eco

The power board (marked **`YiKA-THA V3.1`**, also printed `ZD-90F`) holds:

| Part | Job |
|---|---|
| Transformer, 4 diodes, big capacitor | Low-voltage supply: the **~17 V rail** |
| Regulator on a small heatsink (+ small capacitor) | The **5 V** for the display board (red wire) |
| **One relay**, `GOLDEN GK-C-1A-12D` (30 A, 12 V coil, one normally-open contact) | Switches the heating element: the **white** wire |
| Diode across the relay coil, resistor R1 | Coil protection / coil current |
| **Buzzer** `BUZ` | The beep: the **yellow** wire |
| X2 capacitor, varistor, fuse | Mains filtering and protection |

So the element is either fully on (~2.38 kW) or off. Measured on the second unit with a
smart plug, in every combination of white and yellow (yellow alone, both together for
10 minutes): yellow never changes the heating power, it only clicks the buzzer.

The remote's Eco / HIGH-LOW button doesn't change the heating power on this model (one
on/off relay, no steady half power): on the 2400 W non-smart model it only **stops the
display animation**. The **smart** (Tuya) version does have a real Eco with steady half
power; its electronics are different.
This config offers an optional **Low** that pulses the relay instead
(see [Power level and energy](#power-level-and-energy)).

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
- The remote uses NEC, **address `0xFF00`**. Power button (toggle) = command **`0xAD52`**.
  Also seen: `0xBB44` (UP or DOWN, repeats while held), `0xBE41`, `0xBF40`, and the
  Eco button (display animation on/off) = **`0xB649`** (decoded from a raw capture).

### Remote buttons (from the manual)

ON/OFF, UP/DOWN (set temperature or timer after SET), **HIGH/LOW** (Eco), SWITCH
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
| Divider | 2 or 3 | **Top** (U1 leg → GPIO10) and **bottom** (GPIO10 → G), bottom ≈ 1.5–2 × top: **470 Ω + 910 Ω** (unit 2), 10 kΩ + 15 kΩ, 1 kΩ + 2 kΩ, **or three equal resistors**: one on top, two in series at the bottom (unit 1: 3 × 910 Ω) |
| *(optional)* 10 kΩ resistor | 1 | Relay pull-down GPIO5 → G |
| *(recommended)* 10 kΩ resistor | 1 | In series with the NTC wire (GPIO3), see [limitations](#known-limitations) |
| Thin silicone wire | | ~10 cm pieces |
| Multimeter | | Continuity, DC volts, DC mA |
| Soldering iron, sharp hobby knife, flux | | For cutting the U1 leg |
| Magnifier / microscope | | U1 is a 1.27 mm-pitch SOP; it helps a lot |
| Kapton tape / heat-shrink | | Insulation |
| *(for Step 3)* smart plug with power metering | | To see HIGH / LOW watts |

**Why the divider:** U1 runs on 5 V, so its relay pin goes up to 5 V. ESP32-C3 pins are
**not 5 V tolerant**. 470 Ω from the U1 leg to the GPIO and 910 Ω from the GPIO to GND gives
5 V × 910 / 1380 = **3.3 V**, a clean "high" for the ESP. **Never swap them** (too low, the
ESP always reads off) and never use a bottom resistor much bigger than 2 × the top (too
high for the ESP). Measure loose resistors with a multimeter before using them.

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
   fills in the remote codes.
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

On the first unit the R16 pin was the **6th leg from pin 1** on U1's lower row (photo 7).
Leave R15 / Q5 (the buzzer) alone.

**Heater plugged in, original board connected (DC volts, black probe on VSS):**
- Red ≈ 5 V.
- White ≈ 17 V in standby, **0 V** when switched ON with the remote (room colder than U1's
  set temperature).

If white doesn't behave like this, **stop**: your board differs.

---

## Step 3: Setup checks, nothing cut yet

Here the ESP only **listens**, while U1 still runs the heater exactly as stock. This checks
the read-back, the remote's codes and whether U1 keeps its set temperature after a power
cut.

### Wire the listen-only connections

Heater unplugged, ESP **not** on USB.

| Display board point | ESP32-C3 Super Mini | Purpose |
|---|---|---|
| `VDD` pad (+5 V) | **5V** | Power |
| `VSS` pad (GND) | **G** | Ground |
| NTC connector **upper pin** (next to C5) | **GPIO3** (via 10 kΩ, recommended) | Temperature (listen only) |
| IR receiver **OUT** leg | **GPIO6** | Send codes into U1 |
| IR receiver **OUT** leg | **GPIO7** | Listen to / capture the remote |
| **U1 leg that feeds R16** | wire → **470 Ω → GPIO10**, and **910 Ω GPIO10 → G** | Read U1's heat output |

```
U1 leg ── wire ── 470 Ω ──┬── GPIO10          or, with three equal resistors:
                          │                   U1 leg ── wire ── 910 Ω ──┬── GPIO10
                        910 Ω                                           │
                          │                                           910 Ω
                          G                                             │
                                                                      910 Ω
                                                                        │
                                                                        G
```

Both give about 3.3 V at GPIO10. Rule for equal resistors: **one on the U1 side, two on
the G side** (the other way round gives only 1.7 V and the ESP always reads "off").

**Solder the wire to the U1 leg itself** (the upper "shoulder", close to the chip body),
**not** to the R16 pad: in Step 4 you cut the leg near the PCB, and the tap has to stay on
U1's side. Easiest: both resistors at the ESP end (they meet at the GPIO10 pin), only a
thin wire goes to the leg.

Don't connect GPIO5 yet: before the cut it would fight U1.

### Run the checks

Plug the heater in. Open the device's **logs** in the ESPHome Device Builder.

1. **Capture the remote codes.** Press every button on the remote once. Each press logs a
   line like:

   ```
   Received NEC: address=0xFF00, command=0xAD52 command_repeats=1
   ```

   Note the command for **SET** and **UP** and put them in the substitutions (`ir_set`,
   `ir_up`). ON/OFF should be `0xAD52`.

2. **Set U1's own set temperature to 45 °C.** Switch the heater ON with the remote, press
   **SET**, then hold or keep pressing **UP** until the display shows **45**. Wait until it
   returns to the room temperature.

3. **Check the read-back.** Remote ON: **U1 heat output** goes **On** within ~1 s and the
   log shows `U1 heat output: ON`. Remote OFF: **Off**. With a multimeter (black on G):
   the U1 leg ~5 V and GPIO10 ~3.3 V while ON. If it stays Off while the display is ON,
   U1's own set temperature is below the room: step 2.

4. **Does U1 keep its set temperature?** Unplug the heater for 10 s, plug it in, switch it
   ON with the remote. The first number on the display (~5 s) is U1's set temperature.
   - Still **45**: nothing more to do.
   - Back to a lower value: set `u1_set_max_at_power_on: "true"` (needs `ir_set` and `ir_up`).
     The ESP then raises it again after every real power cut. You can also do it by hand
     with the **U1: set own temperature to max** button.

5. **Check the IR path.** Press **U1: send ON/OFF code** in Home Assistant: the display must
   toggle, and the log shows the ESP's own code coming back in as `Received NEC`.

6. **Display animation code.** The remote's Eco button (display animation on/off) is NEC
   address `0xFF00`, command **`0xB649`**, already set as `ir_display`. Its frame is
   often not decoded as NEC in the log (the start gets clipped); to see it, change
   `dump: nec` to `dump: all`, press Eco and decode the `Pronto` line. Check it with
   **IR test: code** = `0xB649` + **IR test: send** while the display is ON.

Update the substitutions and install the config again (wirelessly).

---

## Step 4: Cut the U1 leg and wire the relay

Heater unplugged, ESP **not** on USB.

```
U1 leg ──┬──✂── pad ── R16 (1 kΩ) ── Q6 base ── white wire ── relay
         │       └─ GPIO5 here (+ optional 10 kΩ to G)
         └─ 470 Ω → GPIO10, 910 Ω to G   (already there from Step 3)
```

1. **Cut the U1 leg that feeds R16** close to the PCB, at the foot of the leg, and bend the
   upper part up slightly so the two ends can't touch. The divider wire stays on the upper
   part. **Don't cut the R15 leg** (that's the buzzer).
2. **Check with continuity:** R16's U1-side pad must **no longer** beep with the U1 leg;
   R16 must still be connected to Q6. Don't rely on looks: the first unit's cut was so clean
   that it is hard to see in photo 7, but continuity confirmed it.
3. Solder **GPIO5** to **R16's U1-side pad**. Optional: 10 kΩ GPIO5 → G keeps the relay off
   while the ESP boots.

> **Keep it reversible:** cut the leg cleanly at one point, so it can be soldered back to its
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

## Step 5: Relay test and first heating

1. Plug the heater in (no USB on the ESP). **Setup mode** is still on.
2. **Relay test** (smart plug on the heater): switch **Relay test** on → relay click, about
   2.4 kW on the plug. It switches itself off after 2 minutes.
3. **Temperature:** "Heater sensor temperature" shows a plausible room value
   (see [calibration](#calibrating-the-temperature-sensor)).
4. Switch **Setup mode off**.
5. **Heat:** set mode **Heat** with a target above room temperature → relay clicks, heater
   warms, display switches **ON**. The log shows `SYNC: ... sending ON/OFF` and then
   `U1 outputs: heat=1`.
6. *(optional)* Preset **Eco** → the relay switches on and off every 2.5 minutes; the
   target temperature stays the same.
7. **Off:** relays click off, display goes to **standby**.
8. **Safety checks, do all of them:**
   - Restart the ESP from Home Assistant while heating → it must come back **Off** and the
     display goes to standby.
   - Unplug the heater for 5 s while heating, plug back in → **Off**, display standby.
   - Stop Home Assistant / Wi-Fi for > 5 min while heating → heater switches **Off**.
   - Warm the NTC (e.g. breath / hair dryer) past ~31.5 °C → heater forced **Off**.

---

## Photos

Wire colours, the same on both units (version 2):

| Wire | Display board | ESP32-C3 |
|---|---|---|
| Black | `VSS` | **G** |
| Red | `VDD` (+5 V) | **5V** |
| Blue | R16, U1-side pad | **GPIO5** |
| Green | NTC connector upper pin (next to C5) | **GPIO3** |
| Orange | IR receiver OUT | **GPIO6 + GPIO7** (bridged with solder at the ESP) |
| White | cut U1 leg (the one that fed R16) | divider → **GPIO10** |

(The first unit's version 1 build used a second wire, yellow, for GPIO6; with GPIO6 and
GPIO7 bridged at the ESP one wire is enough.)

**Unit 1 (living room) upgraded to version 2, display board**: white wire on the cut U1
leg, blue on R16's U1-side pad, red `VDD`, black `VSS`, green NTC (top right, next to C5),
orange IR receiver OUT (bottom right).

<img src="photos/10-v2-board-white-wire-u1-leg.jpg" width="320" alt="Display board of unit 1 with the version 2 wires, white wire on the cut U1 leg">

**Unit 1, ESP32-C3 side, divider with three 910 Ω resistors**: white wire → 910 Ω →
**GPIO10**; GPIO10 → 910 Ω → 910 Ω → **G**. Insulate the joint between the two lower
resistors (it rests on the back of the board, next to pads 0 and 1).

<img src="photos/09-v2-esp32-c3-divider-3x910.jpg" width="420" alt="ESP32-C3 Super Mini of unit 1 with a divider of three 910 ohm resistors">

**Unit 2 (bedroom), ESP32-C3 side, divider 470 Ω + 910 Ω**: red **5V**, black **G**, green
**GPIO3** (NTC), dark blue **GPIO5** (relay via R16), orange to the IR receiver OUT with
**GPIO6 and GPIO7 bridged** with solder, and the read-back divider: the **white** wire from
the cut U1 leg → **beige 470 Ω** → **GPIO10**, **blue 910 Ω** from **G** to **GPIO10**.
Insulate the bare resistor legs (Kapton or heat-shrink) and keep them clear of pads 8 and 9.

<img src="photos/08-v2-esp32-c3-divider.jpg" width="420" alt="ESP32-C3 Super Mini, version 2 wiring with the 470/910 divider on GPIO10">

The numbered photos below are from the first unit's version 1 build.

**1. Back of the display board, all wires connected**

<img src="photos/01-board-overview.jpg" width="420" alt="Back of the ZD-90F display board with all six ESP wires soldered">

**2. ESP32-C3 Super Mini side**: black/red on G/5V, blue/yellow/orange on GPIO5/6/7,
green on GPIO3

<img src="photos/02-esp32-c3-wiring.jpg" width="420" alt="ESP32-C3 Super Mini with six wires soldered">

**3. R16 / Q6 (blue wire) and the NTC connector (green wire on the upper pin, next to C5)**.
R15 / Q5 / R17 (the buzzer line, left alone) are just left of R16 / Q6; the 4-wire cable to
the power board (yellow, white, red, black) is on the right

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
toggle. In version 2 it **reads U1's relay leg**, so it always knows:

- **U1 heat output** on → U1 is ON (that's why U1's own set temperature must be above the
  room: at 45 °C). Changes shorter than 1 s are ignored.
- When Home Assistant changes Heat / Off and U1 doesn't match, the ESP sends the ON/OFF code
  once and waits up to 8 s for U1's leg to confirm. U1 beeps, like with the remote.
- Reaching the target temperature doesn't send anything: the display stays ON while the
  thermostat idles.
- If U1 doesn't follow a code, the ESP **doesn't keep trying** (that could toggle the display
  back and forth). It turns on **U1 sync problem**, logs why, and tries again at the next
  change or when you press **U1: resync**.
- After a boot the ESP reads the legs, so a restart can't leave the display inverted.

**Follow the original remote** (switch, off by default):
- **On:** a remote press is followed. Remote ON → Heat (refused if there's no valid
  temperature reading), remote OFF → Off. U1 switching itself off
  (its timer or open-window cut-off) also turns the heater Off.
- **Off:** the remote is ignored and the ESP puts U1 back to what Home Assistant says.
- Don't use UP/DOWN on the remote: they change **U1's** set temperature, not the thermostat's.
  Below room temperature U1 stops reporting heat, which looks like OFF.

Log lines to look for:

```
SYNC: mode=HEAT, U1 off -> sending ON/OFF
ir: sending NEC address 0xFF00 command 0xAD52
U1 heat output: ON
relay: relay ON
```

### Boot behaviour

After every boot or power cut the thermostat starts in **Off** (safe), with the **last target
temperature** you set (stored in flash as `saved_target`) and the last preset (Boost/Eco). If
you'd rather resume heating exactly as before a power cut, set
`on_boot_restore_from: memory` instead (and remove the `climate.control` step in `on_boot`);
consider the safety implications of a heater restarting unattended.

The number shown for ~5 s after switching ON is U1's own set temperature (45), not the
thermostat's target.

---

## Display animation

- **Display animation** (switch on the device card) turns the screen animation on or off
  by sending the Eco code into U1. It only works while the display is ON.
- U1 always switches on with the animation running. With **Animation auto off** on
  (default), the ESP turns it off **Animation off after** seconds later (default 20 s,
  5–600 s). Both are settings in Home Assistant.
- The ESP doesn't read the animation back: it assumes "on" every time U1 switches on and
  keeps track of its own codes. A press on the remote's Eco button isn't seen, so the
  switch can be wrong until the next time the display turns on.

---

## Power level and energy

- The power level is the heater's **preset** in Home Assistant (like the smart model's
  Eco/Boost): **Boost** = High, **Eco** = Low. It is remembered across reboots, and
  switching it keeps your target temperature.
- **Boost (High):** the relay follows the thermostat.
- **Eco (Low):** while the thermostat wants heat, the relay is on for **Low: on time** and off for
  **Low: off time**. Both are settings on the device page in Home Assistant (minutes,
  0.5–15, remembered across reboots; default 2.5 / 2.5 → half power on average). The panel
  heats in full-power bursts; with 2.5 / 2.5 the relay (30 A) switches 12 times an hour.
  Other shares: 2 / 4 ≈ one third, 4 / 2 ≈ two thirds. A new value applies from the next
  on/off step.
- **Power (estimated)** is `power_high_w` while the relay is on, 0 W otherwise.
  **Energy (estimated)** integrates it (kWh, `total_increasing`) and can go straight into
  the Home Assistant **Energy dashboard** as an individual device. Set `power_high_w` to
  what your smart plug measures.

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

1. Heater unplugged. Add the divider: a wire from the **cut U1 leg** (upper part), 470 Ω to
   **GPIO10**, 910 Ω from GPIO10 to G (or another pair with the same ratio, see Parts).
2. Flash [`cosmic-beam.yaml`](cosmic-beam.yaml) with the same `name`, so Home Assistant keeps
   the entities, and your own secret names. It starts in **Setup mode**: check the read-back
   (Step 3, point 3), then switch it off.

The `Display: resync` button and the stored display belief of version 1 are gone; the old
entities can be deleted in Home Assistant.

---

## Reverting the conversion

The conversion is reversible if you cut the U1 leg cleanly. Nothing else on the
original board is modified: the other ESP wires are only soldered to existing pads and
listen-only points.

1. Heater unplugged. Desolder the ESP wires and the divider from the `VDD`, `VSS`, R16, NTC,
   IR receiver points and the U1 leg.
2. Bend the cut leg back down and solder it to its pad (add a short piece of thin wire if
   the gap is too wide).
3. Check with the multimeter: R16's U1-side pad must **beep with the U1 leg** again.
4. Plug the heater in and test with the original remote: ON gives a relay click and heat,
   OFF switches it off, and the display behaves as before.

A rough cut (pads torn up, a leg broken off) is harder to undo; in that case use a short
wire from the U1 leg to the R16 pad.

---

## Known limitations

- **Tested on two units** (same model, same board revision). Verified on both: read-back,
  heating with the display in step, display animation and its auto off (the animation code
  doesn't affect heating). Unit 1 also: follow the original remote. Unit 2 also: Setup mode
  and relay test. The Eco preset (pulsed Low) is the least tested part: report issues.
- **No steady half power:** the power board has one on/off relay. Low pulses it.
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
| U1 heat output never changes | Divider wired to the wrong side of the cut, or to the R16 pad instead of the U1 leg, or a short between the two resistors. Measure the leg: ~5 V while U1 heats, ~3.3 V on GPIO10. |
| U1 heat output flickers on/off | Loose joint or touching resistor leads at the divider. Insulate each joint. |
| Heater doesn't beep anymore | The R15 leg (buzzer) was cut: solder it back. Only the R16 leg is cut. |
| No `Received NEC` lines in the log | GPIO7 isn't on the IR receiver's OUT leg. |
| Relay only clicks the first time | Thermostat minimum times. This config uses 5 s. |
| Temperature ~4 °C off | Recalibrate (see above). |
| ESP boot-loops right after flashing a used board | Flash encryption / old firmware: `erase-flash --force` in download mode, then flash again. |
| Wi-Fi `Auth Expired` | `output_power: 8.5dB` (already in the config). |
| Works on the bench, drops off once the case is closed | Metal chassis shielding: reposition the ESP's antenna end toward the plastic display window, see [Wi-Fi inside the metal chassis](#wi-fi-inside-the-metal-chassis). |

---

## Version history

| Version | Date | Changes |
|---|---|---|
| **2.5** | Dec 2026 | Unit 1 (living room) upgraded to version 2. Divider alternative with **three equal resistors** (1 on the U1 side, 2 in series on the G side; unit 1 uses 3 × 910 Ω). Photos of unit 1's display board with the white U1-leg wire and its 3 × 910 Ω divider; one wire-colour table for both units (GPIO6 + GPIO7 bridged, one orange IR wire). Firmware unchanged apart from the version number. Unit 1 tested on v2.5: read-back, follow the original remote, display animation auto off. |
| **2.4** | Dec 2026 | **Display animation** switch on the card (sends the remote's Eco code, `ir_display`), **Animation auto off** with **Animation off after** (default 20 s after the display turns on). **IR test: code / send** to try remote codes from Home Assistant. Eco button decoded: `0xB649` (default `ir_display`). README: "At a glance" summary, remote code table, photo of the version 2 ESP wiring with the divider. Tested on unit 2 (read-back, IR, sync, relay, display animation). |
| **2.3** | Dec 2026 | Power level moved onto the heater card as **presets: Boost (High) / Eco (Low)**, like the smart model; the separate Power level entity is gone (kept internally to remember the choice). Switching preset keeps your target temperature. The old "Home" preset is gone. |
| **2.2** | Dec 2026 | **Low: on time** / **Low: off time** are now settings in Home Assistant (minutes, remembered) instead of substitutions. README: model named (Cosmic Beam 2400 W, item 10031977, non-smart), the remote's Eco button only stops the display animation. |
| **2.1** | Dec 2026 | Corrected after measuring the second heater: the power board has **one relay**; the yellow wire (Q5/R15) is the **buzzer**, not a low-power relay. Second relay, GPIO4, GPIO1 and `low_power_relays` removed; the R15 leg stays connected so U1 keeps beeping. **Low** now pulses the relay. Read-back divider 470 Ω / 910 Ω (any ~1:2 pair), 1 s debounce on U1's leg. Quiet `setup_guard`. README: power board parts, captured remote codes. |
| **2.0** | Dec 2026 | Second heater build. **Reads U1's relay legs** (10k/15k dividers on GPIO10 / GPIO1) instead of remembering the display state: no stored belief, no resync needed, a restart can't invert the display. **Low power**: second relay (yellow, Q5/R15) on GPIO4, `Power level` High/Low, `low_power_relays` for the two possible power-board designs, second relay only switched without load. **Setup mode** (new devices): listen-only, remote code capture (`dump: nec`), relay tests with auto-off. Optional **follow the original remote**. U1 set temperature to max (button, optional after power cuts). **Estimated power / energy** sensors. ESP chip temperature with 90 °C cutoff. `project` version shown in Home Assistant, restart button. Old config kept as `cosmic-beam-v1.yaml`. |
| **1.0** | Nov 2026 | First build (living-room heater). One cut (R16 leg), main relay on GPIO5, NTC on GPIO3, display kept in step by sending the power code and remembering U1's state (`Display: resync` button), safety logic (boot Off with remembered target, 3 h limit, sensor fault, HA unreachable). |

---

## License

MIT, see [LICENSE](LICENSE). No affiliation with Blumfeldt (Klarstein) / Chal-Tec. Brand names are
used only to identify the hardware.
