# Archery Timer — GPIO 26 Buzzer Wiring Handoff

Side-project notes (not RTK-related). Lives on branch `claude/gpio26-buzzer-pin-ANaW6`.

## Hardware

- **Adapter**: Seengreat HUB75 ESP32 board (dual-socket: S3 and V4)
- **MCU**: ESP32-DevKitC V4 (the original ESP32, NOT the S3)
  - Confirmed because GPIO 26 only exists on V4; S3 has no GPIO 26
- **Goal**: Wire piezo/active buzzer to GPIO 26 for archery timer start/end beeps

## GPIO 26 location on ESP32-DevKitC V4

With USB pointing down, GPIO 26 is on the **LEFT column, 10th pin from the top**.
Sandwiched between GPIO 25 (above) and GPIO 27 (below).

GPIO 26 is **free** — not used by HUB75 wiring per the Seengreat V4 pin table.

## Sockets are NOT bus-tied

The two sockets on the Seengreat adapter route HUB75 signals to **different GPIOs**
on each chip (e.g., "R higher bit data" → IO37 on S3, IO18 on V4). So you cannot
use the empty S3 socket to reach the V4's GPIO 26. Wire to the V4 side only.

## Wiring (simple case — small active buzzer)

```
Buzzer (+)  ──►  GPIO 26 on V4 socket (or labeled "26"/"IO26" breakout pin)
Buzzer (−)  ──►  any GND pin on the adapter
```

Verify with multimeter continuity from V4 socket GPIO 26 to candidate breakout pins
before soldering.

## Wiring (loud / magnetic buzzer, >20mA)

ESP32 GPIO max ~12mA continuous. Use NPN transistor (2N2222 / S8050 / 2N3904):

```
GPIO 26 ──[1kΩ]──► Base
Buzzer (+) ──► 3.3V or 5V rail
Buzzer (−) ──► Collector
              Emitter ──► GND
(Optional 1N4148 flyback diode across buzzer, stripe to +)
```

## Test sketch (verify pin before final mount)

```cpp
void setup() { pinMode(26, OUTPUT); }
void loop() {
  digitalWrite(26, HIGH); delay(500);
  digitalWrite(26, LOW);  delay(500);
}
```

Beeps on/off every half second = correct pin.

## Open items when picking back up

- [ ] Confirm buzzer type (active vs passive, current draw)
- [ ] Decide direct vs transistor drive
- [ ] Integrate `beep(duration_ms)` helper into archery timer code
- [ ] Pick beep pattern: start (1 long), warning (short pip), end (3 short)
