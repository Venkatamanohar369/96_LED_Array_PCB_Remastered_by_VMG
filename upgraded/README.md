# 96_LED_Array V2 — Upgraded Single-Sided 96-LED Array PCB

> **Project Status:** **NOT FABRICATED OR TESTED** (cannot yet be physically tested or fit-checked)  
> **Credits:** V2 PCB designed by Venkata Manohar G (upgraded from the May 2025 V1 T-Works prototype; 90% work by Venkata Manohar G, 10% AI used for PCB calculations, improvements, and suggestions).  
> **Original V1 Reference (Untouched):** [`../original/`](../original) (`60.0 × 110.0 mm`) — Designed and built by Venkata Manohar G (May 2025, T-Works Hyderabad).  
> **Upgraded V2 Directory:** [`upgraded/`](./) (`60.0 × 136.0 mm`)

## V2 3D PCB Renders (All Views)

| V2 3D Top View (`v2_3d_top.png`) | V2 3D Bottom View (`v2_3d_bottom.png`) | V2 3D Isometric View (`v2_3d_iso.png`) |
| :---: | :---: | :---: |
| ![Upgraded 96 LED Array V2 top 3D render](./kicad_renders/v2_3d_top.png) | ![Upgraded 96 LED Array V2 bottom 3D render](./kicad_renders/v2_3d_bottom.png) | ![Upgraded 96 LED Array V2 isometric 3D render](./kicad_renders/v2_3d_iso.png) |

---

## 1. Overview & Circuit Architecture

`96_LED_Array V2` preserves the single-sided (`B.Cu`) through-hole layout of V1 (`96` white `5 mm` LEDs in `3` banks × `4` series LEDs × `8` parallel columns = `24` strings) while upgrading current sharing, input protection, decoupling, microcontroller voltage safety, and silkscreen clarity:

- **Input Connector (`J1`):** 4-pin `2.54 mm` header labeled `GND`, `+5V`, `+12V`, `PWM`, plus **`PWM: ACTIVE LOW`**.
- **Overcurrent Protection (`F1`):** `500 mA` resettable PPTC polyfuse (`Bourns MF-RHT050`, `Fuse:Fuse_Bourns_MF-RHT050`) in series with `+12V_IN` $\rightarrow$ `+12V_FUSED`.
- **Reverse-Polarity Protection (`Q3`):** `FQP27P06` P-channel MOSFET (`Package_TO_SOT_THT:TO-220-3_Vertical`, `-60 V`, `-27 A`, `R_DS(on) ≤ 70 mΩ`, `V_GS(max) = ±25 V`), wired **Pin 1 (G) = `GND`**, **Pin 2 (D) = `+12V_FUSED`**, **Pin 3 (S) = `+12V_PROT`**.
- **Input Decoupling (`C1`, `C2`):** `C1 = 100 µF, 25 V` electrolytic (`CP_Radial_D6.3mm_P2.50mm`) + `C2 = 100 nF` ceramic (`C_Disc_D5.0mm_W2.5mm_P5.00mm`) placed after `Q3` across `+12V_PROT` to `GND`.
- **Per-String Current Ballasting (`R101–R108`, `R201–R208`, `R301–R308`):** `24 × 240 Ω` (`1/4 W`, vertical `DIN0207 P2.54 mm`) resistors—one per 4-LED string—replacing V1's shared `10 Ω, 2 W` resistor (`R1`).
- **`3.3 V` / `5 V` Safe Active-Low PWM Driver (`R4, R7, R5, Q2, R2, R3, Q1`):**
  - `R4 = 4.7 kΩ` (`+5V` to `PWM_IP`) + `R7 = 6.8 kΩ` (`PWM_IP` to `GND`) gives an unloaded divider voltage of `2.96 V` (`3.10 V` at `+5.25 V`) and, with `R5 = 2.2 kΩ` and `Q2` base (`V_BE = 0.7 V`) loading it, holds open-circuit `PWM_IP` at **`1.70 V`** (`1.76 V` at `+5.25 V`).
  - Active-low operation: `PWM = LOW (0 V)` $\rightarrow$ `Q2` OFF $\rightarrow$ `R2/R3` pull `Q1` gate to `~10.8 V` $\rightarrow$ `Q1` (`CSZ44V`) **ON** (LEDs **ON**). Floating or `HIGH (3.3 V / 5 V)` $\rightarrow$ `Q2` ON $\rightarrow$ `Q1` gate `~0.1–0.2 V` $\rightarrow$ LEDs **OFF**.
- **`5 V` Power Indicator (`R6, D97`):** `1 kΩ` + Red `5 mm` LED (`PWR_LED`) on `+5V` to `GND`.

---

## 2. V1 Bench Measurements & V2 Engineering Estimates

### V1 Measured Baseline
- Nominal supply: $V_{IN} = 12.0\text{ V}$
- Measured across `R1` ($10\,\Omega$): $V_{R1} = 1.835\text{ V} \implies I_{total,v1} = 183.5\text{ mA}$, $I_{str,v1} = 7.646\text{ mA/string}$ (`24` strings)
- Average 4-LED string voltage: $V_{str} \approx 12.0 - 1.835 = 10.165\text{ V}$ ($\approx 2.541\text{ V}$ per LED)

### V2 Estimates (Before Fabrication & Bench Test)
1. **Per-String `240 Ω` Ballasts (`R101–R308`):**
   - Equivalent parallel resistance: $R_{eq} = 240\,\Omega / 24 = 10.0\,\Omega$.
   - Nominal power per resistor at `7.25 mA`: $(0.00725)^2 \times 240 = 12.6\text{ mW}$ (`>19×` margin on `0.25 W`; `37.5 mW` even at `12.6 V` & `2.4 V/LED`; `0.198 W < 0.25 W` even if 2 LEDs short).
2. **`F1` (`MF-RHT050`) & `Q3` (`FQP27P06`) Voltage Drop & LED Current Estimate:**
   - `F1` datasheet resistance (`23 °C`): $R_{min} = 0.48\,\Omega$ (initial min), $R_{1max} = 1.10\,\Omega$ (1 hr post-trip max), $I_{hold} = 0.50\text{ A}$, $I_{trip} = 0.92\text{ A}$.
   - `Q3` datasheet $R_{DS(on)} = 0.055\,\Omega$ typ / $0.070\,\Omega$ max @ $V_{GS} = -10\text{ V}$.
   - First-order estimate at constant $V_{str} \approx 10.165\text{ V}$ (including `~1.08 mA` through `R2+R3`):
     - **At $R_{F1} = 0.48\,\Omega$, $R_{Q3} = 0.055\text{–}0.070\,\Omega$:** `F1` drop $\approx \mathbf{84\text{ mV}}$, `Q3` drop $\approx \mathbf{10\text{–}12\text{ mV}}$, `+12V_PROT` $\approx 11.90\text{–}11.91\text{ V}$, estimated total LED current $\approx \mathbf{173.9\text{–}174.2\text{ mA}}$ (**`~7.25–7.26 mA/string`**, `-5%` vs. V1).
     - **At post-trip $R_{1max} = 1.10\,\Omega$, $R_{Q3} = 0.070\,\Omega$:** `F1` drop $\approx \mathbf{182\text{ mV}}$, `Q3` drop $\approx \mathbf{12\text{ mV}}$, `+12V_PROT` $\approx 11.81\text{ V}$, estimated total LED current $\approx \mathbf{164.3\text{ mA}}$ (**`~6.85 mA/string`**, `-10.5%` vs. V1).
     - Real bench current will vary slightly with nonlinear LED $V_F(I)$ and resistor tolerances.
3. **`PWM_IP` Open-Circuit Voltage (`R4 = 4.7 kΩ`, `R7 = 6.8 kΩ`, `R5 = 2.2 kΩ`, `V_BE = 0.7 V`):**
   - Unloaded divider: $V_{th} = 2.96\text{ V}$, $R_{th} = 2.78\text{ k}\Omega$.
   - Loaded base current: $I_B = \frac{2.957 - 0.7}{2.779\text{k} + 2.2\text{k}} = 0.453\text{ mA} \implies V_{\text{PWM-IP}} = 0.7 + 0.453\text{ mA} \times 2.2\text{ k}\Omega = \mathbf{1.70\text{ V}}$ (`1.76 V` at `+5.25 V`).

---

## 3. Datasheet & Footprint Notes
- **`Q3` (`FQP27P06`):** [onsemi FQP27P06-D.PDF](https://www.onsemi.com/pub/Collateral/FQP27P06-D.PDF) — `2.54 mm` pitch, `0.775 × 0.48 mm` nominal lead (`0.91 mm` diagonal) fits `1.10 mm` drill (`1.17 mm` max-corner tolerance can be snug).
- **`F1` (`Bourns MF-RHT050`):** [Bourns mfrht.pdf](http://www.bourns.com/docs/product-datasheets/mfrht.pdf) — `5.10 × 1.20 mm` offset pads match footprint; `0.51 mm` lead wire fits `0.71 mm` drill cleanly.
- **`Q1` (`CSZ44V`):** No primary official PDF could be opened in this environment (`Datasheet: ~` in library); specs (`60 V, 55 A, R_DS(on) ≤ 10 mΩ, TO-220AB`) rely on KiCad custom symbol metadata, indexed third-party summaries, and the proven V1 board (`2.54 mm` pitch, `1.10 mm` drill).

---

## 4. V1 vs. V2 Changes Summary

| Area | V1 (`96_LED_Array`) | V2 (`96_LED_Array_V2`) |
|---|---|---|
| **Dimensions** | `60.0 × 110.0 mm` | `60.0 × 136.0 mm` (`+26.0 mm` height) |
| **Copper Layer** | Single-sided `B.Cu`, `0` vias, `0` zones | Single-sided `B.Cu`, wide 45°-mitered traces, `0` vias, `0` zones |
| **Ballast Resistors** | Single shared `R1` (`10 Ω, 2 W`) | `24 × 240 Ω, 0.25 W` (`R101–R308`) |
| **Protection** | None | `F1` (`500 mA` PTC) + `Q3` (`FQP27P06` P-MOSFET) |
| **Decoupling** | None | `C1` (`100 µF, 25 V`) + `C2` (`100 nF`) on `+12V_PROT` |
| **PWM Pull-Up** | `R4 = 1 kΩ` to `+5V` (`3.66 V` loaded / `5.0 V` unloaded) | `R4 = 4.7 kΩ` + `R7 = 6.8 kΩ` (`1.70 V` loaded / `2.96 V` unloaded) |
| **Silkscreen** | `GND, +5V, +12V, I/P`, component values, `96 White LED Array-12V - Designed by Venkata Manohar G` | `GND, +5V, +12V, PWM`, `PWM: ACTIVE LOW`, component values (`R101–R308 240R`, `R7 6.8k`, etc.), `96 White LED Array-12V \| Rev 2.0`, `Designed by Venkata Manohar G`, `NOT FABRICATED OR TESTED` |

---

## 5. V2 Project Files
- KiCad Project: [`96_LED_Array_V2.kicad_pro`](96_LED_Array_V2.kicad_pro), [`96_LED_Array_V2.kicad_sch`](96_LED_Array_V2.kicad_sch), [`96_LED_Array_V2.kicad_pcb`](96_LED_Array_V2.kicad_pcb)
- Schematic & 1:1 Print PDFs: [`96_LED_Array_V2_Schematic.pdf`](96_LED_Array_V2_Schematic.pdf), [`96_LED_Array_V2_B_Cu_1to1_Print.pdf`](96_LED_Array_V2_B_Cu_1to1_Print.pdf)
- Fabrication Files: [`gerbers/`](gerbers/) ([`gerbers/96_LED_Array_V2_Gerbers.zip`](gerbers/96_LED_Array_V2_Gerbers.zip)), [`BOM.csv`](BOM.csv)
- Visuals: [`kicad_renders/`](kicad_renders/) (`v2_3d_top.png`, `v2_3d_bottom.png`, `v2_3d_iso.png`)
- **Engineering Docs:** [`PCBRecordings.md`](PCBRecordings.md)

---

## 6. Known Issues (Not Yet Fixed)
- **`H2` mounting hole vs. `/GND` trace clearance:** The `/GND` trace passes `2.88 mm` (`2.876 mm`) from the `H2` (`3.0 mm` drill) hole center (`0.58 mm` outside the `4.6 mm` pad), so a metal M3 screw head (`Ø5.5–6.0 mm`) or flat washer (`Ø7.0 mm`, `r = 3.50 mm`) may touch/short `/GND` (use a nylon washer or narrow-head screw until rerouted).
- **`Q1` / `Q3` TO-220 drill tolerance:** `Q1` (`CSZ44V`) and `Q3` (`FQP27P06`) use `1.10 mm` drills; nominal TO-220 leads (`0.775 × 0.48 mm`, `0.912 mm` diagonal) fit, but datasheet maximum-size leads (`1.00 × 0.60 mm`, `1.166 mm` diagonal) may bind.
- **No explicit Pin 1 labels for `Q1` / `Q3`:** `F.Silkscreen` lacks explicit `1` / `G` Pin 1 text for `Q1` and `Q3` (relies on the rear tab double-line outline and `B.Cu` square Pin 1 pad).
