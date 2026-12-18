# PCB rev B

Exported from EasyEDA Pro 4.1.128.

**State: laid out, not ordered, not tested.** The design rule check has no
error. An independent check of the Gerber files found no short and no open
connection. Do the checks in "Before you order" first.

![Rev B in EasyEDA, top and bottom layers together](harvesp-rev-b-pcb.png)

*EasyEDA view of all layers from the top. The bottom-layer text shows
mirrored. The H1 labels (bottom) and the H4 labels (top) overlap in this
view.*

| File | Contents |
| --- | --- |
| `harvesp-rev-b-gerber.zip` | Gerber and drill files for the PCB order |
| `harvesp-rev-b-bom.tsv` | Bill of materials with LCSC part numbers (tab-separated) |
| `harvesp-rev-b-pnp.tsv` | Pick-and-place positions (tab-separated) |
| `harvesp-rev-b.enet` | Netlist (EasyEDA JSON format) |
| `harvesp-rev-b.epro` | EasyEDA Pro project with rev A and rev B. Open it with File → Open → EasyEDA Pro |
| `harvesp-rev-b-drc.txt` | Result of the PCB design rule check |

The account fields in the project file are empty. The file header opens in
EasyEDA, but a full open of the cleaned file is not tested. The datasheet
links are removed from the netlist, BOM and pick-and-place files. Use the
LCSC part number to find each datasheet.

## Board

- 2 layers, 1.6 mm, 17.75 × 38.52 mm. The outline is the rev A outline.
- All SMD parts are on the top side. H2 is a through-hole part on the
  bottom side.
- The ESP32-C3 SuperMini plugs into the sockets P1 and P2. These are
  low-profile sockets, 5.0 mm high (LCSC C27985233, HC-PM254-5.0H-1x8PZ).
  The SMD parts under the module are 2.8 mm high or less (C1A to C1C,
  D case).
- Tracks: 0.25 mm for signals. `PANEL_5V`, `VIN_SW`, `+5V` and `GND` are
  0.4 mm or wider. There is no copper pour. GND is routed as tracks.
- Vias: 0.3 mm drill. Headers: 1.1 mm holes. H3: 1.2 mm holes.

What is where:

- At H1: the debug header H4, the clicker header H3, the optocoupler U1,
  and D1.
- At the USB end of the module: the load switch U3 with C3, C4, C5 and
  R11.
- Under the module: C1A to C1C, and the dividers R3 to R10.
- At H2: the buffer U4 with C6 and R12, and R1.

## Heights for the enclosure

Heights are above the top face of the board, except where the table says
otherwise.

| Part | Height | Source |
| --- | --- | --- |
| Board | 1.6 mm thick | Order setting |
| Sockets P1 and P2 | 5.0 mm | [Socket drawing](https://datasheet.lcsc.com/datasheet/pdf/a6a18e66785cda9296bc3e7dab433e33.pdf) |
| Module bottom face, with the plastic spacer of its pins on the socket | about 7.5 mm | Spacer 2.5 mm, unverified |
| Module top, USB-C included | about 12 mm | Module height 4.5 mm, unverified |
| C1A to C1C, under the module | 2.8 ± 0.3 mm | KEMET T520 datasheet, page 9 |
| H3 and H4, vertical pin headers | about 8.5 mm | Typical value, unverified |
| H1, H2 | Right-angle headers | |

The 3D model in EasyEDA still shows 8.5 mm sockets and an E-case
capacitor (4.1 mm). Use the values in the table.

The sockets take the square 0.64 mm pins of the module, by the drawing of
the contact (0.64 × 0.4 mm). The drawing does not say it directly. Do a
test fit before you solder the sockets.

## Checks that passed

- The pad nets of the PCB are equal to the schematic netlist (88 pins).
- Design rule check: 0 errors of any type, 0 ratlines.
- Design → Import Changes updated the links of C3, C6 and R1 after they
  changed to JLC basic parts. Their positions did not change. One pad of
  C6 moved by 0.001 mm with the new footprint.
- An independent check rendered the Gerber and drill files and traced the
  copper. Each net connects as the netlist says, with no short and no open.
  The minimum track is 0.229 mm, the minimum gap 0.200 mm, the minimum
  annular ring 0.15 mm, and the minimum copper-to-edge distance 0.32 mm.
- Polarity: C1A to C1C have the + mark at pad 1 (`+5V`). D1 has the cathode
  bar at pad 1 (`VIN_SW`).
- The text on the bottom silkscreen reads correctly from the bottom side.

## How the board fits the panel

H2 plugs onto the 6-pin header of the panel. The cable plugs onto H1.

Fit the board so that its top side (the module side) faces the same way as
the component side of the panel board (the side with the PIC). Then H2
pin 1 meets panel pin 1, and the cable goes onto
H1 the same way as it went onto the panel header. This comes from the pad
positions and the photos of the panel. A real fit is not tested.

H2 is not keyed. If you turn the board over, H2 pin 1 meets panel pin 6.
Then the 5 V supply goes to the latch line of the PIC.

The square solder pad on the display side of the panel is at panel pin 6,
not at pin 1. See [docs/findings.md](../../../docs/findings.md#panel-connector).

## Before you order

1. Check that the fit above suits the new enclosure. The enclosure is not
   designed yet. It gets designed around this board, with the heights in
   "Heights for the enclosure". Nobody checked that the USB plug of the
   module clears H3, H4 and the cable.
2. In the JLC order, exclude the through-hole parts H1 to H4, P1 and P2 from
   assembly, and solder them by hand. H2 goes on the bottom side.
3. In the JLC placement preview, check pin 1 of each part below. The
   positions are in mm, from the pick-and-place file.

   | Part | Rotation | Pad 1 | Pad 1 net |
   | --- | --- | --- | --- |
   | C1A | 0° | 11.26, −5.97 | `+5V` (the + side) |
   | C1B | 0° | 11.26, −10.79 | `+5V` (the + side) |
   | C1C | 0° | 11.26, −15.62 | `+5V` (the + side) |
   | D1 | 90° | 16.31, 0.96 | `VIN_SW` (the cathode) |
   | U1 | 90° | 13.87, 2.54 | |
   | U3 | 90° | 13.52, −0.17 | |
   | U4 | 0° | 12.73, −21.57 | |

4. Check the JLC stock of C116744 (C1A to C1C) in the BOM upload. LCSC had
   few in stock.

## Known limitations

- The antenna end of the module is over H2. U4, C6, R1, R12, some tracks
  and 5 vias are under the antenna. There is no copper pour. The effect on
  the Wi-Fi range is not measured.
- The part designators are about 0.6 mm high. They can be hard to read.
  The connector labels are 1.0 mm high.
- The outline of U4 on the silkscreen uses 0.10 mm lines from the library
  footprint. They can be missing on the board.
- The EasyEDA 3D model of C1A to C1C is an E case (4.1 mm). The real part is
  a D case (2.8 mm).

## Bring-up

Read the open points in
[docs/findings.md](../../../docs/findings.md#rev-b-schematic). Before you
connect power:

1. Fit the board onto the panel without the cable.
2. Measure 0 Ω from H1 pin 1 to PIC pin 20 (VDD).
3. Measure 0 Ω from H1 pin 4 to PIC pin 19 (VSS).
