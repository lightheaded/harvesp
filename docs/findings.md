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
"Protocol notes"). No pin has a second connection to the PIC. The wire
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

The rev B schematic is a copy of rev A with the fixes below. It is not laid
out and not ordered. The schematic still uses the rev A pin map, and it
marks each panel net "unverified" in its name: `PANEL_5V_UNVERIFIED` and
`J3_UNVERIFIED` to `J6_UNVERIFIED`. The measured pinout shows that this pin
map is wrong (see "Rev A known issues", item 1).

| Rev A issue | Rev B change |
| --- | --- |
| 1. Wrong pinout | Not fixed. Pin 2 must not connect to GND. Change the pin map to the measured pinout before you lay out the board. |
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

Open points for rev B:

- The divider loads each panel line with 30 kΩ to GND. If a line is 5 V,
  its GPIO sees 3.3 V. Check that this load is acceptable after the bus
  levels are measured with an oscilloscope.
- The polarity of pad 1 on the C1A to C1C footprint is not checked yet.
  Check it on the PCB before you order.
- The EasyEDA 3D model of the capacitors is an E case (4.1 mm). The real part
  is a D case (2.8 mm). Use the real height for the enclosure.
