# 96_LED_Array (V1) — Original Hardware & Upgrade Notes

Single-sided (`B.Cu`) **KiCad 10** documentation and layout for the **`60.0 × 110.0 mm` 96 White LED Array (12V)** hardware, alongside the [`upgraded/`](../upgraded) V2 design (`60.0 × 136.0 mm`).

Designed and built by **Venkata Manohar G** (fabricated in **May 2025** at **T-Works, Raidurgam, Hyderabad**, across from T-Hub, with the help of a mutual friend for around **₹470** / ~₹470–₹500). Upgraded V2 PCB ([`upgraded/`](../upgraded)) designed by **Venkata Manohar G** (90% work by Venkata Manohar G; 10% AI used for PCB calculations, improvements, and suggestions).

> **Status Overview**
> - **Original V1 (`./`):** Physical hardware — **fabricated at T-Works (May 2025), hand-soldered, tested, and working well** (`12 V` nominal supply, **`1.835 V`** measured across `R1 = 10 Ω, 2 W` $\implies$ **`~184 mA`** (`183.5 mA`) total, `~7.65 mA/string`, `~2.54 V/LED`; photos in [`photos/`](./photos), KiCad renders in [`kicad_renders/`](./kicad_renders)).
> - **Upgraded V2 ([`../upgraded/`](../upgraded)):** Upgraded directly from this baseline. Passes KiCad 10 ERC and DRC (with schematic parity); **V2 not fabricated or tested.**

## Design Purpose & Fabrication Process (T-Works, May 2025)

1. **Purpose & Design Choices:** Built as a custom 96-LED 12 V array PCB to drive 96 white 5 mm LEDs efficiently with PWM brightness control. Instead of wiring 96 LEDs on a breadboard or perfboard, the single-sided KiCad layout arranges them into 24 parallel strings of 4 series LEDs with all traces on `B.Cu` and zero vias for fast, clean, cost-effective through-hole fabrication.
2. **When & Where:** Bare board fabricated in **May 2025** at **T-Works in Raidurgam, Hyderabad** (right across from T-Hub) with the help of a mutual friend. Gerber and drill files exported from KiCad were submitted to their PCB prototyping lab (~**₹470**, approx. ₹470–₹500). The original May 2025 KiCad files and Gerbers were lost to Windows corruption. The files here were rebuilt later from the physical board by **Venkata Manohar G**.
3. **Fabrication & Assembly (T-Works Bare Board + Home Electronics Lab Soldering):**
   - CNC-drilled all through-holes for the 96 LEDs, resistors, header, and driver transistors at T-Works' PCB prototyping lab.
   - Imaged and chemically etched the `B.Cu` copper pattern on copper-clad FR-4 to remove unwanted copper.
   - Applied green solder mask over the bottom layer (exposing only copper pads) with white top-side silkscreen labels.
   - Sourced components from a distributor using the BOM, then populated them from the top and hand-soldered all leads on the bottom pads in my home electronics lab.

## Original Hardware & V1 KiCad 3D Renders

| Original Board — Front (`photos/Top.jpeg`) | Original Board — Copper Side (`photos/Bottom.jpeg`) | Original V1 — 3D Top View | Original V1 — 3D Bottom View |
| :---: | :---: | :---: | :---: |
| ![Original 96 LED Array PCB component side](./photos/Top.jpeg) | ![Original 96 LED Array PCB single-sided copper side](./photos/Bottom.jpeg) | ![Original 96 LED Array V1 top 3D render](./kicad_renders/96_LED_Array_F.Cu_top_3d_view.png) | ![Original 96 LED Array V1 bottom 3D render](./kicad_renders/96_LED_Array_B.Cu_bottom_3d_view.png) |

Directories & Files:
- [`photos/`](./photos) — Original physical hardware photographs (`Top.jpeg`, `Bottom.jpeg`).
- [`kicad_renders/`](./kicad_renders) — V1 2D and 3D KiCad renders.
- [`gerbers/`](./gerbers) — V1 Protel Gerbers, Excellon PTH/NPTH drill files, drill maps, and [`96_LED_Array_Gerbers.zip`](./gerbers/96_LED_Array_Gerbers.zip).
- **KiCad 10 Project & Docs:** [`96_LED_Array.kicad_pro`](./96_LED_Array.kicad_pro), [`96_LED_Array.kicad_sch`](./96_LED_Array.kicad_sch), [`96_LED_Array.kicad_pcb`](./96_LED_Array.kicad_pcb), [`96_LED_Array_Schematic.pdf`](./96_LED_Array_Schematic.pdf), [`96_LED_Array_B_Cu_1to1_Print.pdf`](./96_LED_Array_B_Cu_1to1_Print.pdf), [`BOM.csv`](./BOM.csv), and [`../CONNECTIONS.md`](../CONNECTIONS.md).
- **Upgraded V2:** [`../upgraded/`](../upgraded) ([`README.md`](../upgraded/README.md), [`PCBRecordings.md`](../upgraded/PCBRecordings.md)).

## V1 Bill of Materials

Full BOM is in [`BOM.csv`](./BOM.csv):

| Ref | Qty | Value / Part | Package / Footprint | Notes |
|---|---|---|---|---|
| `D1–D96` | 96 | White `5 mm` LED (`5.8–5.9 mm` flange) | `LED_THT:LED_D5.0mm` | `3` banks × `8` parallel strings of `4` series LEDs |
| `D97` | 1 | Red `5 mm` LED (`PWR_LED`) | `LED_THT:LED_D5.0mm` | `5 V` power indicator |
| `R1` | 1 | `10 Ω, 2 W` | `96_LED_Array_Custom:R_Axial_DIN0617_L17.0mm_D6.0mm_P22.86mm_Horizontal` | Shared LED array ballast (`1.835 V` measured) |
| `R2, R4, R6` | 3 | `1 kΩ` (`0.25 W`) | `R_Axial_DIN0207_..._P10.16mm_Horizontal` | Gate pull-up, PWM pull-up, `D97` limit |
| `R3` | 1 | `10 kΩ` (`0.25 W`) | `R_Axial_DIN0207_..._P10.16mm_Horizontal` | `Q1` gate pull-down to `GND` |
| `R5` | 1 | `2.2 kΩ` (`0.25 W`) | `R_Axial_DIN0207_..._P10.16mm_Horizontal` | `Q2` base resistor |
| `Q1` | 1 | `CSZ44V` N-MOSFET | `Package_TO_SOT_THT:TO-220-3_Vertical` | Low-side array switch (`1=G, 2=D, 3=S`) |
| `Q2` | 1 | `BC547` NPN | `Package_TO_SOT_THT:TO-92_Wide` | Inverting PWM stage (`1=C, 2=B, 3=E`) |
| `J1` | 1 | Header `1×04` (`2.54 mm`) | `PinHeader_1x04_P2.54mm_Vertical` | `GND`, `+5V`, `+12V`, `I/P` |
| `H1, H2` | 2 | `3.0 mm` mounting holes | `96_LED_Array_Custom:MountingHole_3.0mm_Compact_Pad` | Isolated mechanical holes |
