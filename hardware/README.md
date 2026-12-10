# Ogham hardware

KiCad 10 sources and a ready-to-upload fabrication package for the shipping
board revision, **ogham-merged-v1.1**.

| | |
|---|---|
| Main PCB | 50 × 110 mm, 2-layer, double-sided SMT |
| Panel | 10 HP (50.5 × 128.5 mm) |
| Depth behind panel | ~32 mm including power-cable clearance — skiff-friendly |
| Supply | Eurorack ±12 V; the Seed runs from +12 V through a series Schottky, and an on-board +5 V regulator feeds the display and logic |
| MCU | Electro-Smith Daisy Seed (STM32H750), on pin-header standoffs |

Only this revision is published. Earlier prototypes (`ogham-logic`, `ogham-ui`
and their v0.2 iterations) are not included, so there is nothing here to
fabricate by mistake. The previous revision, v1.0, is in the git history - its
last commit is `f816389` - for anyone repairing a board built from it.

## What changed from v1.0

- **Display supply filter.** On v1.0 the display's multiplexed LED current was
  audible on the outputs as a faint buzz that grew with brightness. v1.1 feeds
  the display's +5 V through `R_DISP1` (10 ohm) with `C_DISP_BULK1` (470 uF) and
  `C_DISP1` (100 nF) on the display side, at `J_DISP1`, which removes it.
- **V/oct and clock input loading.** `R_CLK_IN1` and `R_VOCT1` go from 10k to
  100k and `R_VOCT2` from 18k to 180k, so a source with some output impedance
  is no longer pulled flat. The divider ratio is unchanged.
- **Board-revision strap.** `R_REV1` ties Seed pin 14 (D13) to ground, so the
  pin reads low on v1.1 and high on v1.0. Nothing reads it yet.
- **Test pads on the rear.** `TP1` GND, `TP2` -5 V, `TP3` +5 V, `TP4` -12 V,
  `TP5` +12 V, `TP6` +3V3, `TP7` VOCT_ADC. Bare copper, not in the BOM.
- **Ground stitching vias** between the pours.
- **Panel 2.1.** Round 3.2 mm mounting holes at the Doepfer positions in place
  of slots - see *Panel* below.

One firmware serves both revisions, and the hand-soldered parts are the same,
so the build guide applies to either board.

## Layout

| Path | Contents |
|---|---|
| `ogham-merged-v1.1/` | Schematics (hierarchical: power, MCU, CV I/O, audio, UI), PCB, netlist |
| `panel/` | Panel artwork as SVG, and the panel as a fabricable PCB (`PanelPCB-v2/`) |
| `production/` | Gerbers, BOM, placement, IPC netlist, and the interactive BOM |

The schematic is a two-level hierarchy: `ogham-merged-v1.1` is the root, and it
pulls in `ogham-logic-v2.0` (→ power, MCU, CV I/O) and `ogham-ui-v0.2` (→ audio,
UI). Those two keep the sheet names they had when the design was two separate
boards — they are **not** old revisions, they are live sub-sheets of this one.

## 3D models are not included

The PCB references five third-party 3D models. They are other people's files, in
one case 34 MB of one, and several arrived without a licence attached, so they
are not redistributed here. Everything else the board needs is in this
repository; only the 3D viewer is affected, and the board fabricates,
assembles and works without them.

The references are `${KIPRJMOD}`-relative, which means KiCad resolves them
against the project directory. Create `hardware/_libs/` and drop the files in
at these paths and the 3D view fills in with no edit to the PCB:

| Path under `hardware/_libs/` | Part | Source | Licence |
|---|---|---|---|
| `AudioJacks/AudioJacks.3dshapes/PJ398SM_Hex_nut.step` | Thonkiconn PJ398SM jacks | [clacktronics/AudioJacks](https://github.com/clacktronics/AudioJacks) | MIT |
| `kicad-3dmodels/potentiometers/ALPHA-RD901F-40.step` | Alpha 9mm pots | [dhaillant/kicad-3dmodels](https://github.com/dhaillant/kicad-3dmodels) | GPL-3.0 |
| `TM1637/YAAJ_4_Digit_LED_Display_0_36_Dots_TM1637_PinHeader_Left_cp.step` | TM1637 display | [yet-another-average-joe/KiCad-Chinese_Modules](https://github.com/yet-another-average-joe/KiCad-Chinese_Modules) | not stated upstream |
| `DaisySeed/ES_Daisy_Seed_Rev7-1.step` | Daisy Seed | Electro-Smith | not stated on the copy used here |
| `Encoder/EC11E1834403/3D/EC11E1834403.stp` | EC11 encoder | manufacturer model; provenance not recorded | unknown |
| `vendor/2MS1T1B1M2QES--3DModel-STEP-56544.STEP` | Mode toggle switch | manufacturer model | unknown |
| `vendor/TAP106J016SCS.STEP` | Tantalum capacitor | manufacturer model | unknown |

A missing model is a warning, not an error: KiCad opens the board and reports
which ones it could not find. Note also that each jack footprint carries a
second, dead model entry naming `${KICAD9_3DMODEL_DIR}`, a KiCad 9 path
variable that KiCad 10 does not define. The jacks render from the AudioJacks
model above, so that entry can be ignored.

## Browse the design without installing anything

[KiCanvas](https://kicanvas.org) renders KiCad files in the browser, straight
from this repository — pan, zoom, click a symbol, follow a net. Nothing to
install, nothing to download.

| | |
|---|---|
| Schematic and PCB | [Open in KiCanvas](https://kicanvas.org/?github=https://github.com/keeos-io/ogham/tree/main/hardware/ogham-merged-v1.1) |
| Panel PCB | [Open in KiCanvas](https://kicanvas.org/?github=https://github.com/keeos-io/ogham/tree/main/hardware/panel/PanelPCB-v2) |

Both links point at a **directory**, not at a file, and that is deliberate. Given
a single `.kicad_sch` KiCanvas loads it alone, which for a hierarchical design
means the root sheet and nothing below it — you would get a page of sheet symbols
with no way into them. Pointed at the directory it enumerates every file, so all
nine sheets resolve and the board is in the same viewer, behind the file picker
at the top left.

This matters more than convenience: these are **KiCad 10** sources, and KiCad 9
cannot open them at all. Until you have KiCad 10 in front of you, the links above
are the only way to read the circuit.

KiCanvas is a third-party viewer and fetches from GitHub anonymously, so it is
subject to GitHub's rate limits and is nobody's idea of a permanent archive. The
files in this repository are the source of truth; the links are a convenience.

## Having the boards made

The package in `production/` is formatted for JLCPCB assembly, but the gerbers
are standard and will work anywhere. **Read
[`production/JLC-upload-checklist.md`](production/JLC-upload-checklist.md)
before ordering** — it covers the whole flow, including the two things most
likely to cost you a board run.

### ⚠ 1. Nineteen parts are hand-soldered, and are not in the BOM

94 SMD parts are machine-assembled. **19 designators are hand-soldered.** In
v1.1 they are set *Exclude from BOM* and *Exclude from position files* in
KiCad, so they are absent from `bom.csv` and `positions.csv` and the fab never
asks about them. (v1.0 listed them, and each had to be marked Do Not Place by
hand.) That makes them easy to forget, so here is what a board from the fab
still needs:

- **C5** — 10 µF tantalum (`TAP106J016SCS`). This one is easy to miss: it looks
  like an ordinary SMD part in the BOM and it is the **+5 V bulk capacitor**, so
  a board that quietly ships without it is not a board you want.
- **A1** — the Daisy Seed
- **J1** — Eurorack power header
- **8 × jacks** — `J_CLK1`, `J_CVA1`, `J_CVB1`, `J_GATE_IN1`, `J_CV_OUT1`,
  `J_GATE_OUT1`, `J_OUT1`, `J_OUT2`
- **J_DISP1**, **J_DISP_SUPP** — display headers
- **4 × pots** — `RVA1`, `RVB1`, `RVLEVEL1`, `RVRATE1`
- **SW_ENC1** — encoder · **SW_MODE1** — mode toggle

### ⚠ 2. Check rotations before you confirm

Rotation is the classic assembly error — KiCad and the fab disagree about
reference orientation. Step through the placement preview and check the
polarised parts: diode cathodes (D1, D2, D8, D3, D4, D5, D_OCT1, D_OCT2, D6,
D7), IC pin-1 (U1–U7), and Q1's collector/emitter. Check the polarity of
`C_DISP_BULK1` in particular: the 470 uF electrolytic came out reversed in the
fab's preview on the first v1.1 order, and the board file now carries a rotation
offset to correct it. Assembly is **double-sided**, so also confirm the
top-layer parts really are on top.

## Interactive BOM — use this while assembling

[`production/ogham-merged-v1.1-ibom.html`](production/ogham-merged-v1.1-ibom.html)
is a single self-contained file: click a line in the BOM and those parts light up
on the board, front and back, with checkboxes for tracking what you have sourced
and placed. No install, no network — **download it and open it in a browser**.

> GitHub displays committed HTML as source rather than rendering it, so use the
> download button rather than clicking through — the file is useless as text and
> perfectly good once saved.

It carries an **LCSC** column, which doubles as the hand-populate list: a part
with an LCSC number is machine-assembled, and a part **without** one is yours to
solder. `C5` shows its bare MPN `TAP106J016SCS`, and the jacks, pots, encoder and
headers show nothing at all — those are exactly the 19 hand-soldered designators.
The seven test pads are drawn on the board but left out of the list.

Regenerate it with [`gen-ibom.sh`](gen-ibom.sh) whenever the board changes; the
output is committed, so it can otherwise drift from the design. It needs KiCad's
own Python and [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom)
**v2.11.2 or newer** — earlier versions cannot read KiCad 10 files.

## Hand-populated parts

Sources that have worked (UK):

| Part | Qty | Where |
|---|---|---|
| Thonkiconn PJ398SM jacks | 8 | [thonk.co.uk](https://www.thonk.co.uk/shop/thonkiconn/) |
| Alpha 9 mm B10K D-shaft pots | 4 | [thonk.co.uk](https://www.thonk.co.uk/shop/alpha-9mm-pots-dshaft/) - three plain, and one centre-detent for Tone (`RVLEVEL1`) |
| Rotary encoder, Bourns `PEC11R-4120K-S0018` | 1 | Any distributor — Mouser, Farnell, Digi-Key |
| Breakaway pin header | 1 bag | [thonk.co.uk](https://www.thonk.co.uk/shop/60-pin-header/) |
| 2×5 IDC power header | 1 | Mouser / Soundtronics / York Modular |
| Daisy Seed 3, or an original Daisy Seed (Rev 4/5) | 1 | Electro-Smith |
| C5, 10 µF tantalum | 1 | Any distributor — `TAP106J016SCS` or equivalent |

> **Encoder note.** `PEC11R-4120K-S0018` is a 20 mm knurled (T18) shaft with a
> push switch, 18 detents and 18 pulses per revolution — one pulse per detent.
> The **default** firmware build targets it. Two
> batches exist with opposite A/B phase and the firmware cannot tell them apart,
> so if the Func encoder counts down when turned clockwise, flash the other
> build — see [`../firmware/README.md`](../firmware/README.md).
>
> **Why the 20 mm shaft.** Earlier builds fitted the 15 mm `-4115K`, which
> matches the Alpha pots' shaft length but has only a 5 mm bushing - too short
> to leave thread above the panel for a nut. The 20 mm part carries a 7 mm
> bushing, so it takes a securing nut above the panel. It is packed up with
> washers underneath to set its height; the build guide shows how.

## Panel

`panel/` holds the artwork as SVG and as a fabricable PCB, which is how the
panels were actually made — a PCB panel is cheap, flat, and takes the graphics as
silkscreen.

`Ogham Panel Graphics (JLCPCB) v2.svg` is the editable artwork, and
`PanelPCB-v2/` is the KiCad project converted from it — that project, and the
gerbers in its `production/`, are what the built modules use. The first
revision has been removed to leave only one panel to order from; it is still in
the git history if you want it.

The panel is at revision **2.1**: the four mounting holes are 3.2 mm round
holes at the Doepfer A-100 positions, where 2.0 had 4.5 × 3.5 mm slots. The
change was made in the KiCad project, and the gerbers to order from are
`PanelPCB-v2/production/Ogham_Panel_2.1.zip`.

**The fabrication files do not depend on any fonts.** The artwork is stored as
polygons, converted from the SVG, so a panel ordered from
`PanelPCB-v2/production/` comes out right regardless of what is installed on your
machine.

**Editing the SVG does need fonts**, though all three are now free and
redistributable — the v2 artwork replaced Bahnschrift, a Windows system font,
with DINish. See
[`../THIRD-PARTY.md`](../THIRD-PARTY.md) for the full list and what to do on
macOS or Linux.

## Design notes

`ogham_pins.h` in the firmware is the pin-assignment source of truth and matches
this schematic. If you rework the board, keep them in step.

Two constraints worth knowing before you move things: the TM1637 display sits on
**D9/D10 (PB4/PB5)**, which are SPI pins with **no I²C alternate function** — an
I²C peripheral needs different pins. Seed pins 12/13 (PB8/PB9, I²C1) are
unconnected and are the obvious place to go.
