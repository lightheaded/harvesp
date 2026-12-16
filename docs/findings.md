# Findings

This file collects what we know about the Harvia control panel and its
cable. Each statement must come from a measurement or from a public source.
Write "unverified" next to each value that nobody has measured.

> **TODO:** Some sections below are not complete. Each TODO stays until
> somebody adds measured data.

## Panel connector

Source: resistance measurements on one panel, with the cable disconnected.
Each header pin was measured to all 28 pins of the PIC16F73 in the panel.

The panel has a 6-pin right-angle male header. The cable has a 6-way crimp
housing. The pitch is about 2.5 mm (12.58 mm from pin 1 to pin 6). It is not
known if the pitch is 2.5 mm or 2.54 mm.

| Pin | Wire colour | Function | Connects to |
| --- | --- | --- | --- |
| 1 | Pink | +5 V supply | 0 Ω to PIC pin 20 (VDD) |
| 2 | Grey | Clock | 82 Ω to PIC pin 27 (RB6) |
| 3 | Green | Analog temperature | 990 Ω to PIC pin 2 (RA0/AN0) |
| 4 | White | GND | 0 Ω to PIC pin 19 (VSS), 3.6 Ω to PIC pin 8 (VSS) |
| 5 | Blue | Data | 82 Ω to PIC pin 21 (RB0) |
| 6 | Yellow | Latch | 82 Ω to PIC pin 16 (RC5) |

The functions of pins 2, 5 and 6 come from the logic analyzer captures (see
"Protocol notes"). No pin has a second connection to the PIC.

The pin numbers above count from the component side of the panel board:
pin 1 is on the left when the PIC is at the top right and the header is at
the bottom. On the display side, the header has one square solder pad. It
is at pin 6 of this numbering, not at pin 1. Source: photos of both sides
of one panel. The wire
colours are from one cable. Other units can use other colours. To find the
pins on another unit, measure each pin to the VSS and VDD pins of the PIC.

Pin 3 is an analog voltage that the heater unit drives. It has a voltage
when the panel is disconnected. It fell from 3.927 V to 3.621 V when the
room went from 27° to 36°, about 31 mV for each degree. So the sensor is
probably an NTC in the heater unit (unverified).

## Signal levels

Source: a multimeter on each pin to GND, on one panel. The heater was off
(standby) and then on.

| Pin | Function | DC, idle | AC, idle | DC, heater on | AC, heater on |
| --- | --- | --- | --- | --- | --- |
| 1 | +5 V supply | 5.0 V | 0 to 2 V, jumps about once a second | 5.0 V | 0.02 V |
| 2 | Clock | 0.08 V | 0.6 V | 0.12 V | 0.6 V |
| 3 | Analog temperature | 4.38 V | 0 V | 4.36 V | 0 V |
| 4 | GND | 0 V | – | 0 V | – |
| 5 | Data | 0 V | 0 V | 0.2 V | 0.88 V |
| 6 | Latch | 0 V | 0.2 V | 0.2 V | 0.2 V |

The bus lines are short pulses, so a multimeter shows only an average. These
values are not the high and low levels of the pulses. All lines are
single-ended to GND (pin 4). There is no differential pair.

TODO: high level, low level, rise and fall times of the bus lines, measured
with an oscilloscope.

## Power budget

The panel supply on pin 1 measured 5.0 V, with the heater off and on.

TODO: current that the panel supply can give, current of the board at Wi-Fi
transmit peaks.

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

The clock is header pin 2, the data is pin 5 and the latch is pin 6. See
"Panel connector".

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

1. **Wrong pinout.** The design uses pin 2 as GND and pins 3 to 6 as the
   four bus lines. The measured pinout is different (see "Panel connector").
   Pin 2 is the clock, so the board connects the clock to GND. Pin 4 is GND,
   so line J4 reads GND. Pin 3 is the analog temperature line, not a bus
   line. Do not connect rev A to a panel.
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

The rev B schematic is a copy of rev A with the fixes below. The layout is
in [hardware/pcb/rev-b/](../hardware/pcb/rev-b/). It is not ordered and not
tested. It uses the measured pinout (see "Panel connector").
The panel nets have the names of their functions:

| Header pin | Net | Board connection |
| --- | --- | --- |
| 1 | `PANEL_5V` | D1 to U3, the board supply |
| 2 | `BUS_CLK` | R5/R6 divider to GPIO6 |
| 3 | `TEMP_SENSE` | R12 (100 kΩ) to the U4 buffer, then R3/R4 to GPIO3 |
| 4 | `GND` | Board GND |
| 5 | `BUS_DATA` | R7/R8 divider to GPIO4 |
| 6 | `BUS_LATCH` | R9/R10 divider to GPIO5 |

H1 and H2 connect all six pins one to one, so the panel and the heater unit
stay connected through the board. The debug header H4 has GND, the three bus
lines and the buffered temperature line `TEMP_BUF`.

| Rev A issue | Rev B change |
| --- | --- |
| 1. Wrong pinout | The pin map is the measured pinout. Pin 2 is the clock and pin 4 is GND. |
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
  supply minus the forward voltage of D1. The panel supply measured 5.0 V,
  so VIN is below 5.5 V.
- KEMET T520D337M006ATE015, page 9: the case height is 2.8 ± 0.3 mm.

Bus levels at the GPIO pins, calculated from the datasheets:

- PIC16F7X, DS30325B, page 124: on an I/O port, VOH is VDD − 0.7 V minimum
  at −3.0 mA, and VOL is 0.6 V maximum at 8.5 mA. The PIC VDD measured
  5.0 V, so VOH is 4.3 V or more.
- Each line has 82 Ω in the panel and 30 kΩ on the board, so the current is
  below 0.2 mA. This is less than the test currents above.
- The 10 kΩ / 20 kΩ divider gives 0.665 of the line voltage. A high line
  gives 2.86 V to 3.32 V at the GPIO. A low line gives 0.40 V or less.
- ESP32-C3 datasheet v2.5, page 56: VIH is 0.75 × VDD minimum (2.48 V), and
  the maximum is VDD + 0.3 V (3.6 V). VIL is 0.25 × VDD maximum (0.83 V).
  So both levels are in range. The high level has a margin of 0.38 V.

The heater unit reads the temperature line too (pin 3). A load on that
line can change the temperature that the heater control sees. So the board
reads pin 3 through a buffer, not through a divider:

- MCP6001T-I/OT (U4, LCSC C116490) is a voltage follower. VDD is
  `PANEL_5V`, before D1 and U3. C6 (100 nF) is on VDD. The first rev B
  schematic used the switched +5 V rail. That rail is about 0.4 V lower
  because of D1, so the follower clipped near the measured pin 3 voltage
  (see "Temperature range of the buffer").
- MCP6001, DS20001733L, page 3: the input bias current is ±1 pA (typical).
  The supply range is 1.8 V to 6.0 V. The input common-mode range is
  VSS − 0.3 V to VDD + 0.3 V.
- MCP6001, page 3: the absolute maximum on an input is VSS − 1.0 V to
  VDD + 1.0 V, and ±2 mA. R12 (100 kΩ) is in series with the input. If pin 3
  is higher than VDD, for example while U3 turns on, R12 keeps the input
  current below 50 µA.
- MCP6001, page 1: on SOT-23-5, pin 1 is VOUT, pin 2 is VSS, pin 3 is VIN+,
  pin 4 is VIN− and pin 5 is VDD. VOUT connects to VIN−.
- MCP6001, page 3: the output swings to VDD − 25 mV.
- ESP32-C3 datasheet v2.5, page 21: GPIO3 is ADC1_CH3. Page 57: with
  ATTEN3, the range is 0 to 2500 mV. R3/R4 (10 kΩ / 10 kΩ) halve the buffer
  output. The highest pin 3 voltage that we measured is 4.38 V, so GPIO3
  sees about 2.19 V. The buffer output cannot go above `PANEL_5V`
  (5.0 V measured), so GPIO3 stays at or below about 2.49 V.

Temperature range of the buffer, calculated from the datasheets:

- MCP6001, page 3: the output swings to VDD − 25 mV.
- SS14 (MDD SS12–SS1200, page 2, read from the curve): the forward voltage
  is about 0.40 V at the board current. On the switched rail, U4 VDD is
  about 4.6 V, and the output stops at about 4.57 V.
- Pin 3 fell about 31 mV for each degree (see "Panel connector"). It
  measured 3.927 V at 27°. So on the switched rail the reading clips near
  6° (calculated, unverified). On `PANEL_5V` the clip is near −7°.
- The pin 3 curve is probably not linear (NTC, unverified). Use these
  values only as an estimate.

Open points for rev B:

- The bus levels are calculated from the datasheets, not measured. The
  calculation is correct only if the PIC drives the bus lines as outputs.
  The captures show this, but it is not measured (see "Protocol notes").
  Measure the levels with an oscilloscope at bring-up.
- The source impedance of pin 3 is not measured. The buffer input has
  100 kΩ in series and a bias current of about 1 pA, so the load is very
  small, but nobody has measured the line with the board connected. Measure
  pin 3 with and without the board before you use the board on a sauna.
- The panel supply current is not measured. D1 and U3 leave about 0.5 V
  of headroom at the regulator of the module at a Wi-Fi transmit peak
  (calculated). At bring-up, measure the sag of pin 1 under load.
- U3 makes `+5V` rise in about 25 ms (CT = 10 nF). The reset delay of the
  module is much shorter, so the ESP32-C3 can start before its supply is
  stable (unverified). At bring-up, switch the panel power off and on
  50 times and check that the board starts each time.
- The EasyEDA 3D model of the capacitors is an E case (4.1 mm). The real part
  is a D case (2.8 mm). Use the real height for the enclosure.
