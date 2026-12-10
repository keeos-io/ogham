# JLCPCB Upload Checklist — Ogham v1.1 (ogham-merged-v1.1)

Files: `Ogham_V1.1_PCB_1.1.zip` (gerbers) · `bom.csv` · `positions.csv`
Board: 50 × 110 mm, 2-layer. Assembly: **double-sided SMT** (59 parts bottom / 35 top) + hand-soldered THT.

What changed from v1.0: display supply filter (R_DISP1, C_DISP1, C_DISP_BULK1),
board-revision strap (R_REV1), V/oct + clock input resistors (R_CLK_IN1, R_VOCT1 → 100k; R_VOCT2 → 180k),
back-side test pads TP1–TP7 (bare copper, not in the BOM or CPL), GND stitching vias.

---

## 1. Upload files
- [ ] Upload `Ogham_V1.1_PCB_1.1.zip` → confirm JLC preview shows both copper layers, silk, and the board outline (50 × 110 mm)
- [ ] Check the back silkscreen shows the test pad labels (GND, -5V, +5V, -12V, +12V, +3V3, VOCT_ADC)
- [ ] Turn ON "PCB Assembly" → upload `bom.csv` and `positions.csv`
- [ ] Assembly side = **both / top+bottom** (SMD is on both layers)

## 2. Hand-soldered parts — already excluded
Since 2026-11-16 all 19 hand-soldered parts (jacks, pots, encoder, mode switch, J1, J_DISP1, J_DISP_SUPP,
C5, A1) are set **Exclude from BOM** and **Exclude from position files** in KiCad, so they are not in
`bom.csv` / `positions.csv` and JLC never sees them. (Before that, J_DISP1's value `TM1637` was auto-matched
by JLC to the TM1637 **IC**, C2962580.)

- [ ] BOM page shows **28 rows / 94 parts**, every row matched, **no "Unmatched components"**
- [ ] No TM1637 part anywhere in the cost breakdown
- [ ] JLC warns about the same LCSC number on several rows — expected: JLC splits each row into top and
      bottom, and C14663, C21190, C25803, C25804, C138687 are used on both sides. Tick both rows of each

## 3. Verify part rotations/polarity in JLC's placement preview
Rotation is the classic assembly error (KiCad vs JLC reference orientation). The CPL matches v1.0's
(which JLC built correctly) apart from the 4 new parts, so spend the time on those first:

- [ ] **New in v1.1, all on the bottom:** **C_DISP_BULK1** (470µF electrolytic — check the **polarity** mark; it came out reversed on the first upload and now carries `FT Rotation Offset` = 180 in KiCad, so it should be right — still look), R_DISP1, C_DISP1, R_REV1
- [ ] **Diode cathodes** — D1, D2, **D8** (SS14); D3 (1N4148); D4, D5, D_OCT1, D_OCT2 (BAT54WS); D6, D7 (1N5819WS)
- [ ] **IC pin-1** — U1 (LM4040), U2 (L7805), U3 (MCP6004), U4, U7 (TL072), U5 (74AHCT1G125), U6 (LM393)
- [ ] **Q1** (MMBT3904) collector/emitter orientation
- [ ] Spot-check a couple of the SMD parts on the **top** layer render (double-sided — confirm they're on the correct side)

## 4. Parts / stock confirmation
- [ ] **U1 LM4040 (C156291, LM4040C50FTA)** — confirm in stock at order time (1 per board). Substituted for C156302 on 2026-09-12; JLCPCB places this part, so kits, build guide and manuals are unaffected
- [ ] **New parts** — confirm in stock: C_DISP_BULK1 **C4747954** (KNSCHA 470µF 10V, 6.3×7.7), R_DISP1 **C22859** (10Ω 0603), R_VOCT2 **C22827** (180k 0603). R_REV1 uses the existing 1k (C21190)
- [ ] Note any **Extended parts** loading fee (TL072, MCP6004, LM4040, LM393, 74AHCT1G125 are likely Extended, ~$3 one-time each; C_DISP_BULK1 probably is too)

## 5. Place order
- [ ] Review price (double-sided SMT costs more than single-sided)
- [ ] Confirm and order

---

## 6. Front panel order (separate JLC order — `../panel/PanelPCB-v2/production/Ogham_Panel_2.1.zip`)
The panel is an FR4 PCB with no electrical function. **Every** hole, slot and cutout is non-plated, and the
front copper is decorative. Without saying so, JLC queries it by email (the v1 panel order was held up on
exactly this). Do this on **every** panel order:

- [ ] Upload **`Ogham_Panel_2.1.zip`** — Doepfer-spec mounting holes (3.2 mm round, 7.5 / 43.06 mm from the left, 3.0 mm from top and bottom).
- [ ] Confirm `README.txt` is inside the zip (it is in `Ogham_Panel_2.1.zip`) — it states the points below
- [ ] Paste this into the order **Remark** box:

  > Front panel, no electrical function. ALL holes, slots and internal cutouts are NON-PLATED (NPTH) - do not
  > plate any hole, slot or cutout. The PTH drill file is intentionally empty. Internal openings come from the
  > Edge_Cuts layer (15 openings, route them) and the NPTH drill file (4 mounting holes, 3.2 mm, drill them). Front copper is
  > decorative artwork only: where copper meets a routed edge, cut through it - do not pull the copper back,
  > add plating or copper thieving, or change the copper/silkscreen artwork.

- [ ] Options: FR4, 2 layers, 50.5 × 128.5 mm, **1.6 mm**, black mask, white silkscreen, **ENIG** (not HASL — the copper artwork is visible), 1 oz copper
- [ ] **High-precision silkscreen printing** — it is **not** on the main form: open the **extended options** section near the bottom and set it there. Legend strokes are 0.188 mm against a 0.15 mm standard minimum, so standard printing blurs them
- [ ] **Mark on PCB → Remove Mark** (no JLC order number printed on the visible panel)
- [ ] **Delivery format → Single PCB** (not panelised by JLC — rails, V-cuts or mouse bites would mark the edges)
- [ ] Edge plating / castellated holes / gold fingers **off**
- [ ] Optional: **paper between PCBs** to protect the black mask and ENIG in transit
- [ ] **No PCBA** on the panel (the BOM/CPL are empty) — decline the free 24-hour build if it is offered, since it requires PCBA
- [ ] ⚠ This note is for the **panel only**. The main board (sections 1-5) **must** have plated holes — never add this remark to the main board order

---

### Hand-solder yourself after boards arrive (the parts excluded from assembly above)
8× Thonkiconn jacks · 4× Alpha pots · encoder · mode toggle · Eurorack power header · 2× display headers · C5 tantalum · Daisy Seed (on its pin-header standoffs).
