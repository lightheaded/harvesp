# Findings

This file collects what we know about the Harvia control panel and its
cable. Each statement must come from a measurement or from a public source.
Write "unverified" next to each value that nobody has measured.

> **TODO:** Some sections below are still empty. Each one stays empty until
> somebody adds measured data.

## Panel connector

TODO: connector type, number of pins, function of each pin.

Known so far: the passthrough uses a 6-pin connector. Pins 3 to 6 are the
four panel signal lines. The PCB uses pin 1 as +5 V and pin 2 as GND. This
is **unverified**.

## Signal levels

TODO: idle level, active level, rise and fall times, for each line.

## Power budget

TODO: voltage of the panel supply, current that the panel supply can give,
current of the board at Wi-Fi transmit peaks.

## Protocol notes

Source: logic analyzer captures on one panel, made at 10 MS/s with a 5 V
threshold. Three captures: 5 minutes idle, 47 s of button presses, and
20 minutes with the heater on. About 12,500 frames decode without errors.

The panel uses a PIC16F73. Three lines of the cable connect to PIC pins
through 82 Ω each. Together they are one bus: a clocked 8-bit
shift-register bus with a latch. It is not UART and not RS-485.

| Line | PIC pin | Role | Timing |
| --- | --- | --- | --- |
| Clock | 27 (RB6) | 8 high pulses per frame | 230 µs wide, one every ~475 µs. Some pulses are longer, up to 681 µs. This is jitter, not data. |
| Data | 21 (RB0) | One bit per clock pulse | Changes 0.9 to 6 µs (median 1.0 µs) before each clock rising edge. It never changed while the clock was high (80,534 clock pulses). |
| Latch | 16 (RC5) | One pulse per frame | 230 µs wide, 238 µs after the end of the 8th clock pulse. |

The cable header numbers of these lines are in the pinout, which is not
written here yet.

A frame comes every 124 ms (122.7 to 125.3 ms), also when the heater is
off. To decode a frame, read the data line at each clock pulse. Slot 1 is
the first bit on the wire.

| Bits (slot 1 to 8) | State |
| --- | --- |
| `00000000` | Heater off |
| `10000000` | Heater on, elements off |
| `10000011` | First stage |
| `10001111` | Second stage, 1.115 s after the first |
| `10111111` | Third stage, 1.115 s after the second. Full power |

Measured behavior:

- Slot 2 was never 1.
- The stages switch on 1.115 s apart. They switch off together.
- When slot 1 changes, all lines show sub-microsecond noise 9 to 10 ms
  later. This fits the operate time of a relay. So slot 1 probably drives
  a relay in the heater unit (unverified).
- With the setpoint at 40° and the room at 29° to 36°, the stages cycle
  with a period of 57 to 60 s. The off time (`10000000`) grew from 0.7 s
  at 29° to 25.5 s at 36°. So the panel does time-proportional control
  (unverified as the exact control law).

Inferred, not measured:

- The panel drives all three lines, and the heater unit only receives.
  The same routine sets the data line and raises the clock 1 µs later.
  The panel reads the temperature as an analog voltage on another line,
  and it makes the thermostat decision.
- So the bus carries commands only. It does not carry the temperature.
  HarvESP can read the heater state from the bus. It must read the
  temperature from the analog line.

Not known yet:

- The function of slot 2, and which output in the heater unit each slot
  drives.
- What the bus does when the room reaches the setpoint.
- The cause of three short noise bursts in the 20-minute capture that do
  not match a bit change.

## Rev A known issues

PCB rev A is not ordered yet. The design has these known issues:

1. **Unverified pinout.** Nobody has measured the 6-pin pinout and the
   supply voltage. Do not connect rev A to a panel before you measure them.
2. **GPIO21 boot output.** GPIO21 is UART0 TX. The ESP32-C3 ROM bootloader
   prints on it at boot. GPIO21 connects through the TXS0104E to a panel line
   (J4). This output gets to the panel bus at each boot.
3. **The TXS0104E is not correct for unknown bus levels.** Each line of the
   TXS0104E has an internal 10 kΩ pull-up. The pull-ups load the panel lines.
   The level shifter also needs known levels on both sides.
4. **Inrush current.** The 1000 µF capacitor on the panel supply rail causes
   a high inrush current when you connect the board.
5. **USB VBUS back-feed.** The 5 V pin of the ESP32-C3 Supermini module
   connects to USB VBUS. When USB is connected, USB power can flow into the
   panel supply rail.
6. **C1 height.** Capacitor C1 is too tall. It hits the module above it.

## Rev B schematic

The rev B schematic is a copy of rev A with the fixes below. It is not laid
out and not ordered. The pinout and the supply voltage are still not
measured. So the schematic marks each panel net "unverified" in its name:
`PANEL_5V_UNVERIFIED` and `J3_UNVERIFIED` to `J6_UNVERIFIED`.

| Rev A issue | Rev B change |
| --- | --- |
| 1. Unverified pinout | Not fixed. Measure before you order. |
| 2. GPIO21 boot output | Line J4 goes to GPIO6. GPIO21 has no connection. |
| 3. TXS0104E | Removed with R2 and C2. Each line has a 10 kΩ / 20 kΩ divider (R3 to R10) to its GPIO. The board cannot drive a panel line. |
| 4. Inrush current | U3 TPS22918 load switch with C4 = 10 nF on CT. |
| 5. USB VBUS back-feed | D1 SS14 Schottky diode between the panel 5 V pin and U3. |
| 6. C1 height | C1 is now C1A, C1B and C1C: three 330 µF polymer tantalum capacitors, D case. |

Values from the datasheets:

- TPS22918, SLVSD76C, page 14: slew rate (µs/V) = 0.55 × CT (pF) + 30.
  With CT = 10 nF, the slew rate is about 5.5 ms/V. The current into
  990 µF is then about 0.18 A. This value is calculated, not measured.
- TPS22918, page 3: QOD can float, so the QOD pin has no connection. ON must
  not float, so R11 (100 kΩ) pulls ON to VIN.
- TPS22918, page 17: a 1 µF ceramic capacitor (C5) is on VIN.
- TPS22918, page 4: VIN is 5.5 V maximum (recommended). VIN is the panel
  supply minus the forward voltage of D1. If VIN is higher than 5.5 V, U3 is
  out of its range. Measure the panel supply first.
- KEMET T520D337M006ATE015, page 9: the case height is 2.8 ± 0.3 mm.

Open points for rev B:

- The divider loads each panel line with 30 kΩ to GND. If a line is 5 V,
  its GPIO sees 3.3 V. Check that this load is acceptable when the bus is
  measured.
- The polarity of pad 1 on the C1A to C1C footprint is not checked yet.
  Check it on the PCB before you order.
- The EasyEDA 3D model of the capacitors is an E case (4.1 mm). The real part
  is a D case (2.8 mm). Use the real height for the enclosure.
