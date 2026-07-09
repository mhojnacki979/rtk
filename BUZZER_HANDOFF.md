# Archery Timer — Buzzer + Power Chain Full Buildout

Side-project notes (not RTK-related). Lives on branch `claude/gpio26-buzzer-pin-ANaW6`.

---

## Goal

Add a 12V buzzer to the existing archery timer (ESP32-DevKitC V4 + Seengreat
HUB75 adapter + LED matrix), powered from a single wall outlet, with clean
switching from GPIO 26.

---

## Bill of Materials (BOM)

| # | Part | Purpose | Approx cost | Search terms |
|---|------|---------|-------------|--------------|
| 1 | **S-60-12** or MEAN WELL LRS-50-12 | 110V AC → 12V DC 5A supply w/ screw terminals | $10-15 | "12V 5A power supply screw terminal" or "LRS-50-12" |
| 2 | **LM2596 buck converter module** | Steps 12V down to 5V for ESP32/Seengreat | $2 (or $8 for 5-pack) | "LM2596 buck converter module adjustable" |
| 3 | **1-channel 5V relay module** | Switches 12V to buzzer from GPIO 26 signal | $3-5 | "1 channel 5V relay module" |
| 4 | **Your 12V buzzer** | The alarm | — | — |
| 5 | **AC power cord w/ bare wires** OR **IEC C13 cord + inlet** | Feeds mains into the supply | $5-8 | "AC power cord bare wires" |
| 6 | **Hookup wire, 22 AWG** | All the DC-side connections | $8 | "22 AWG hookup wire kit" |
| 7 | **Ferrules or spade lugs** (optional but nice) | Clean screw terminal connections | $10 | "wire ferrule crimp kit" |
| 8 | **Multimeter** (you need this to set the buck voltage) | Verify voltages before connecting ESP32 | $15 | "multimeter" |
| 9 | **Small project enclosure** (optional) | Contains everything safely | $10 | "project enclosure abs" |

**Total parts spend: ~$50-70**, most of which is the multimeter and one-time
tools. Actual per-unit cost of the electronics is under $25.

---

## Component Terminal Reference

Know what each terminal on each part is before you start wiring.

### S-60-12 Power Supply

Screw terminals along one edge, usually labeled:

```
┌───────────────────────────────────────┐
│  [L]  [N]  [ ⏚ ]  [ -V ]  [ -V ]     │
│                    [ +V ]  [ +V ]     │
└───────────────────────────────────────┘
   ▲    ▲    ▲       ▲       ▲
   │    │    │       │       │
   │    │    │       │       └── +12V output #2
   │    │    │       └── +12V output #1
   │    │    └── Earth ground (case)
   │    └── AC Neutral (white wire from wall)
   └── AC Line/Hot (black wire from wall)

Below the +V terminals: two -V (0V / DC ground) screw terminals
```

**⚠️ SAFETY**: The L, N, and ⏚ terminals carry 110V AC. Never touch them
while the unit is plugged in. Unplug the wall cord before ANY wiring
change. Never plug in the AC side until everything is enclosed and safe.

### LM2596 Buck Converter Module

Small green board, 4 pins on the edges + potentiometer:

```
     ┌──────────────────┐
     │                  │
IN+──┤ (+)          (+) ├──OUT+
     │       [POT]      │
IN-──┤ (-)          (-) ├──OUT-
     │                  │
     └──────────────────┘

IN+  : 12V from power supply
IN-  : ground from power supply
OUT+ : adjustable output (you'll set to 5.0V)
OUT- : ground (internally same as IN-)
POT  : brass screw on the blue potentiometer — TURN THIS to adjust output
```

### 1-Channel Relay Module

Two sides. **Low-voltage control side** (3 or 4 pins) and **high-power switching side** (3 screw terminals).

```
   Control side (3-4 pins)          Switching side (3 screw terminals)
   ┌────────────────────────┐       ┌───────────────────────────────┐
   │  VCC    GND    IN      │       │  NC       COM        NO       │
   │  ●      ●      ●       │       │  ▢        ▢          ▢        │
   └────────────────────────┘       └───────────────────────────────┘

VCC : +5V (powers the relay coil)
GND : ground
IN  : signal from GPIO 26

NC  : Normally Closed (connected to COM when relay is OFF)  — we won't use
COM : Common (the "input" of the switch)
NO  : Normally Open (connected to COM when relay is ON)     — we WILL use
```

**⚠️ ACTIVE-LOW vs ACTIVE-HIGH**: Many cheap relay modules are **active-LOW**
(GPIO LOW → relay clicks on, GPIO HIGH → relay off). Check with a multimeter
or the module's silkscreen. If yours is active-LOW, just invert in code:
`digitalWrite(26, LOW)` to beep.

---

## Block Diagram

```
                    ┌──────────────────────────────────────────┐
   110V AC wall ────┤ S-60-12 Power Supply                     │
                    │  L / N / ⏚     -V -V     +V +V           │
                    └──────┬──────────┬──┬───────┬──┬──────────┘
                           │          │  │       │  │
                           │          │  │       │  │
                    ┌──────┼──────────┼──┴───────┴──┼──── 12V rail
                    │      │          │             │
                    │      │          │             ├──► LM2596 IN+
                    │      │          │             │
                    │      │          │             ├──► Relay COM
                    │      │          │
                    │      │          └── GND rail (star point) ─────┐
                    │      │                                          │
                    │      │                                          │
                    │      └──► [all grounds tie here]                │
                    │                                                 │
                    │  ┌─────────────────────────────────┐             │
                    │  │        LM2596 Buck              │             │
                    │  │   IN+ ──► adjust to 5.0V ──► OUT+├──► Seengreat DC 5V input (+)
                    │  │                                 │  ├──► Relay VCC
                    │  │   IN- ──────────────────── OUT- │──┤
                    │  └─────────────────────────────────┘  │
                    │                                        │
                    │                                        ├──► Seengreat DC 5V input (-)
                    │                                        ├──► Relay GND
                    │                                        └──► (common with 12V GND)
                    │
                    │  ┌─────────────────────────────────┐
                    │  │      Seengreat + ESP32          │
                    │  │                                 │
                    │  │  GPIO 26 ────────────────► Relay IN
                    │  │                                 │
                    │  └─────────────────────────────────┘
                    │
                    │  ┌─────────────────────────────────┐
                    │  │           Relay                 │
                    │  │                                 │
                    │  │   COM ──── 12V rail             │
                    │  │   NO  ──── Buzzer (+)           │
                    │  │                                 │
                    │  └─────────────────────────────────┘
                    │
                    │  Buzzer (−) ──► 12V GND (star point)
```

---

## Wire-by-Wire Connection Table

**Do these in order. Verify each row with a tug-test before moving on.**
All wire colors are suggested convention — the electricity doesn't care, but
labeling helps you not fry things.

### Phase 1 — Mains input (AC side)

**⚠️ AC POWER CORD IS UNPLUGGED THE ENTIRE TIME YOU DO THIS.**

| Wire | From | To | Suggested color |
|------|------|-------|-----------------|
| 1 | AC cord LIVE / HOT | S-60-12 **L** terminal | Black |
| 2 | AC cord NEUTRAL | S-60-12 **N** terminal | White |
| 3 | AC cord EARTH GROUND | S-60-12 **⏚** terminal | Green |

### Phase 2 — 12V distribution

| Wire | From | To | Suggested color |
|------|------|-------|-----------------|
| 4 | S-60-12 **+V #1** | LM2596 **IN+** | Red |
| 5 | S-60-12 **-V #1** | LM2596 **IN-** | Black |
| 6 | S-60-12 **+V #2** | Relay module **COM** screw terminal | Red |
| 7 | S-60-12 **-V #2** | Buzzer **(−)** terminal | Black |

### Phase 3 — 5V output & control (do this AFTER Phase 4 calibration)

| Wire | From | To | Suggested color |
|------|------|-------|-----------------|
| 8 | LM2596 **OUT+** | Seengreat DC 5V input **(+)** center pin of barrel jack, OR the 5V input terminal | Red |
| 9 | LM2596 **OUT-** | Seengreat DC 5V input **(−)** barrel sleeve, OR the GND input terminal | Black |
| 10 | LM2596 **OUT+** (splice or second wire) | Relay module **VCC** pin | Red |
| 11 | LM2596 **OUT-** (splice or second wire) | Relay module **GND** pin | Black |
| 12 | Seengreat GPIO 26 breakout pin | Relay module **IN** pin | Yellow |

### Phase 4 — Buzzer output

| Wire | From | To | Suggested color |
|------|------|-------|-----------------|
| 13 | Relay module **NO** screw terminal | Buzzer **(+)** terminal | Red |

Wire 7 already handled Buzzer (−). Done.

---

## Assembly & Test Procedure (do in this exact order)

### Step 1 — Bench parts, no power

Lay all components on a non-conductive surface. AC cord unplugged.

### Step 2 — Wire Phase 1 (AC side)

Make wires 1, 2, 3. Double-check by eye that no bare copper is sticking out
from any screw terminal. If using ferrules, crimp them first — no stray
strands.

### Step 3 — Wire Phase 2 (12V distribution)

Make wires 4, 5, 6, 7. **Do not yet connect the LM2596 OUTPUT side to
anything.** Leave OUT+ and OUT- floating.

### Step 4 — First power-on: calibrate the buck converter

1. Plug the AC cord into the wall.
2. The S-60-12 should power on. LED indicator on the supply lights up.
3. Using a multimeter set to **DC voltage (20V range)**:
   - Red probe on LM2596 **OUT+**, black probe on **OUT-**
   - Read the voltage. It'll probably be some random number like 9.7V.
4. Turn the brass screw on the LM2596 **potentiometer** SLOWLY:
   - Clockwise typically increases output, counterclockwise decreases.
   - Watch the multimeter as you turn.
   - **Set it to exactly 5.00V** (5.0V ± 0.1V is fine).
5. **Unplug the AC cord**. Wait 10 seconds. The output should stay near
   5V briefly then decay — this is normal (capacitor discharge).

### Step 5 — Wire Phase 3 (5V + control)

**AC cord unplugged.** Make wires 8, 9, 10, 11, 12.

Wire 12 (GPIO 26 → Relay IN) — on the Seengreat, find the breakout header
labeled **26** or **IO26** near the V4 socket. Use a female-to-male jumper
wire from that pin to the relay's IN pin.

### Step 6 — Second power-on: test relay clicking

1. AC cord plugged in. Seengreat's power LED should now light up.
2. Flash this test sketch to the ESP32:

```cpp
void setup() {
  pinMode(26, OUTPUT);
}

void loop() {
  // If your relay is ACTIVE-HIGH:
  digitalWrite(26, HIGH); delay(1000);
  digitalWrite(26, LOW);  delay(1000);
}
```

3. You should hear the relay **click on / click off** every second.
4. If nothing clicks: your relay is likely **active-LOW**. Swap HIGH and LOW
   in the code:

```cpp
digitalWrite(26, LOW);  delay(1000);  // relay ON
digitalWrite(26, HIGH); delay(1000);  // relay OFF
```

### Step 7 — Wire Phase 4 (buzzer)

**AC cord unplugged.** Make wire 13 (Relay NO → Buzzer +).

### Step 8 — Final test

1. AC cord plugged in.
2. The test sketch above should now cause the buzzer to **beep on/off**
   every second.
3. If it beeps continuously and won't stop when relay clicks off: you wired
   to **NC** (Normally Closed) instead of **NO** (Normally Open). Move wire
   13 to the NO terminal.

---

## Integrating into the Archery Timer

Once verified working, add a helper to your firmware:

```cpp
constexpr int BUZZER_PIN = 26;
constexpr bool RELAY_ACTIVE_HIGH = true;  // set to false if your relay is active-LOW

void buzzerInit() {
  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, RELAY_ACTIVE_HIGH ? LOW : HIGH);  // start OFF
}

void beep(uint32_t duration_ms) {
  digitalWrite(BUZZER_PIN, RELAY_ACTIVE_HIGH ? HIGH : LOW);
  delay(duration_ms);
  digitalWrite(BUZZER_PIN, RELAY_ACTIVE_HIGH ? LOW : HIGH);
}

// Suggested archery timer patterns:
void startSignal()     { beep(1500); }                    // one long beep
void warningSignal()   { beep(200); }                     // one short pip
void endSignal()       { for (int i=0;i<3;i++){ beep(300); delay(200);} } // three shorts
```

Call `buzzerInit()` in `setup()`, then `startSignal()` / `warningSignal()` /
`endSignal()` at the appropriate moments in your existing timer state machine.

---

## Enclosure notes (recommended)

For a competition timer that gets handled and moved around, put the whole
DC/relay/buck assembly inside a small ABS project box:

- **Never leave AC screw terminals exposed** — put the S-60-12 inside an
  enclosure or use a supply with a plastic cover over the AC side.
- Cut a hole for the AC cord grommet, another for the 12V buzzer wires
  (or use a panel-mount screw terminal).
- Route the 5V wires to a panel-mount USB-C connector or barrel jack that
  feeds the Seengreat's existing 5V input.
- Add a **fuse (5A slow-blow)** in series with the AC hot wire before it
  enters the supply. $2 in-line fuse holder, adds real safety margin.

---

## Open items

- [ ] Verify buzzer type & current draw (check specs on your buzzer)
- [ ] Confirm relay is active-HIGH or active-LOW during bench test
- [ ] Decide on beep pattern per timer state (start / warning / end)
- [ ] Consider enclosure + inline fuse for competition use
- [ ] Optional: swap relay for MOSFET module if buzzer needs faster PWM tones
