# Wiring

**Status: Agreed.**

The project uses low-cost breakout boards, and the layout of their pins varies between sellers. This page therefore uses the chip's own signal names, such as `PWMA` or `SDA`, rather than one board's layout. Check each board against the list at the end before connecting it.

## Power

```
Bench supply +6.0 V ──► TB6612FNG VM           motor power
Pico 3V3(OUT), pin 36 ──► TB6612FNG VCC, AS5600 VCC    logic power
USB ──► Pico

All grounds connected: bench supply, TB6612FNG, AS5600, Pico, Debug Probe
```

| Rule | Why |
|---|---|
| The 6.0 V supply never connects to a Pico pin | The Pico's pins are damaged above 3.3 V |
| About 470 µF, rated 16 V or more, across `VM` and ground, close to the driver | A motor that slows or reverses pushes energy back into the supply, and most bench supplies cannot absorb it |
| 10 kΩ from `STBY` to ground | Keeps the motors off while the Pico starts or is reprogrammed |
| Current limit 0.5 A for first tests, then about 1.5 A per motor | Limits damage from mistakes. Measurements are only valid while the supply stays in constant-voltage mode |
| Connect wires with the power off, and check polarity before switching on | |

## Pico pins

| Signal | Unit 0 | Unit 1 (from M8) |
|---|---|---|
| AS5600 `SDA` | GP4 (pin 6) | GP6 (pin 9) |
| AS5600 `SCL` | GP5 (pin 7) | GP7 (pin 10) |
| I2C controller | I2C0 | I2C1 |
| TB6612FNG speed | GP16 (pin 21) → `PWMA` | GP20 (pin 26) → `PWMB` |
| TB6612FNG direction | GP17 (pin 22) → `AIN1`, GP18 (pin 24) → `AIN2` | GP21 (pin 27) → `BIN1`, GP22 (pin 29) → `BIN2` |
| TB6612FNG standby | GP19 (pin 25) → `STBY` | shared with unit 0 |
| Motor | `AO1`, `AO2` | `BO1`, `BO2` |

**Kept free:**

| Pins | Reason |
|---|---|
| GP0, GP1 (pins 1, 2) | Debug messages to the Debug Probe |
| GP26 to GP28 | Can measure voltages, for example the motor supply |
| GP25 | The on-board LED (on the Pico, not the Pico W) |

`STBY` switches off both channels of the chip together, so GP19 acts as the "all motors off" line, and the 10 kΩ resistor keeps it off until the firmware is ready. Each unit stops on its own by setting `AIN1`/`AIN2` (or `BIN1`/`BIN2`) both low to coast, or both high to brake. See LIB-05 in [Requirements](Requirements).

The encoders are on one side of the Pico and the motors on the other, keeping the motor wiring away from the I2C signals. Each unit's encoder has its own I2C controller, because every AS5600 has the same address.

These pins belong to the FLASTT firmware. Projects using the library choose their own.

## Board checks

Do these before first power-up. Some are part of M1.

### TB6612FNG board

- [x] Find `VM`, `VCC`, `STBY` and the ground pins on this board.
- [x] Check whether the board already has capacitors near `VM`. The board in use has a 470 µF capacitor on `VM`, which meets the power rule above, so no extra capacitor is needed.
- [x] Check the voltage rating printed on that capacitor. It should be 16 V or more. The board in use has a 16 V capacitor.

### Gear motors

- [x] Noise suppression fitted: 100 nF across the motor terminals, and 10 nF from each terminal to the casing, with the casing grounded. This stops electrical noise from the motor brushes reaching the I2C lines.

### AS5600 board

- [x] **`DIR` must not be left unconnected.** It sets which direction of rotation increases the angle, and on many boards it floats, which gives unreliable readings. On the boards in use it is tied to ground.
- [x] **Check for pull-up resistors on `SDA` and `SCL`.** If there are none, add 4.7 kΩ from each to 3.3 V. The Pico's built-in pull-ups are too weak for reliable I2C at 400 kHz. The boards in use are already correctly terminated.
- [x] **Check how the board supplies the chip at 3.3 V.** The AS5600 has two supply pins, and the datasheet describes how to connect them for 3.3 V operation. The boards in use run from 3.3 V.
- [x] `PGO` is tied to 3.3 V on the boards in use. Some boards print it as `GPO` on the silkscreen. Leave `OUT` unconnected.
- [ ] M1 also checks the magnet: its distance and centring affect the readings, and the chip reports whether the field is too weak or too strong.

⚠️ **The firmware never uses the AS5600's "burn" commands.** They write the chip's one-time memory, which is permanent. The settings can be burned only once, and the zero and maximum angles at most three times.
