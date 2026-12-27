# PCB Engineering Decision Log — 96_LED_Array V2 (`PCBRecordings`)

> **Status:** **NOT FABRICATED OR TESTED** (cannot yet be physically tested or fit-checked)  
> **Credits:** V2 PCB designed by Venkata Manohar G (upgraded from the May 2025 V1 T-Works prototype; 90% work by Venkata Manohar G, 10% AI used for PCB calculations, improvements, and suggestions).  
> **Original V1 Reference (Untouched):** [`../original/`](../original) (`60.0 × 110.0 mm`)  
> **Upgraded V2 Directory:** [`upgraded/`](./) (`60.0 × 136.0 mm`)

---

## 1. Design Decisions & Scope of V2
1. **Per-String Ballasting (`R101–R108`, `R201–R208`, `R301–R308`: `24 × 240 Ω`)**: Replaces V1's shared `10 Ω, 2 W` `R1` so forward-voltage tolerances and thermal drift cannot cause current hogging between the 24 parallel 4-LED strings. Equivalent resistance stays $240\,\Omega / 24 = 10.0\,\Omega$.
2. **Reverse-Polarity Protection (`Q3`: `FQP27P06` P-MOSFET)**: Protects LEDs and electrolytic `C1` with only `~10–12 mV` voltage drop instead of sacrificing `~0.7–0.8 V` across a rectifier diode (which would consume nearly half the `1.835 V` LED resistor headroom).
3. **Resettable Overcurrent Protection (`F1`: Bourns `MF-RHT050`)**: `500 mA` hold / `0.92 A` trip PPTC polyfuse upstream of `Q3` on `+12V_IN` $\rightarrow$ `+12V_FUSED`.
4. **Input Decoupling (`C1`: `100 µF, 25 V` + `C2`: `100 nF`)**: Placed downstream of `Q3` on `+12V_PROT` for PWM switching edge decoupling and low-frequency bulk hold-up.
5. **`3.3 V` Controller-Safe Pull-Up (`R4 = 4.7 kΩ` + `R7 = 6.8 kΩ`)**: Prevents V1's `+5V` pull-up (`3.66 V` loaded / `5.0 V` unloaded) from back-feeding `3.3 V` GPIO ESD diodes.
6. **Silkscreen & Credits**: Labels `J1` (`GND, +5V, +12V, PWM`), adds `PWM: ACTIVE LOW`, prints a clean professional watermark (`96 White LED Array-12V | Rev 2.0`, `Designed by Venkata Manohar G`), and marks `NOT FABRICATED OR TESTED`.

---

## 2. Electrical Calculations & Estimates (From V1 Measurement)
- **V1 Baseline:** `12.0 V` supply, `1.835 V` across `10 Ω` `R1` $\implies 183.5\text{ mA}$ total (`7.65 mA/string`), $V_{str} \approx 10.165\text{ V}$ ($\approx 2.54\text{ V/LED}$).
- **`F1` + `Q3` Drop & New LED Current (ESTIMATE):**
  - `F1` (`MF-RHT050` @ 23 °C): $R_{min} = 0.48\,\Omega$, $R_{1max} = 1.10\,\Omega$.
  - `Q3` (`FQP27P06`): $R_{DS(on)} = 0.055\,\Omega$ typ / $0.070\,\Omega$ max @ $V_{GS} = -10\text{ V}$.
  - With `Q1` (`≤ 10 mΩ`) negligible and `R2 + R3` (`~1.08 mA`) included:
    - At $R_{F1} = 0.48\,\Omega$, $R_{Q3} = 0.055\text{–}0.070\,\Omega$: `F1` drop $\approx 84\text{ mV}$, `Q3` drop $\approx 10\text{–}12\text{ mV}$, `+12V_PROT` $\approx 11.90\text{–}11.91\text{ V}$, estimated LED current $\approx \mathbf{173.9\text{–}174.2\text{ mA}}$ (**`~7.25–7.26 mA/string`**, `-5%` vs. V1).
    - At post-trip $R_{1max} = 1.10\,\Omega$, $R_{Q3} = 0.070\,\Omega$: `F1` drop $\approx 182\text{ mV}$, `Q3` drop $\approx 12\text{ mV}$, `+12V_PROT` $\approx 11.81\text{ V}$, estimated LED current $\approx \mathbf{164.3\text{ mA}}$ (**`~6.85 mA/string`**, `-10.5%` vs. V1).
- **`240 Ω` Ballast Dissipation:** `12.6 mW` nominal at `7.25 mA`, `37.5 mW` worst-case normal (`12.6 V`, `2.4 V/LED`), `0.198 W < 0.25 W` even with 2 shorted LEDs in a string.
- **Open-Circuit `PWM_IP` Voltage (With `R5` & `Q2` Base at `V_BE = 0.7 V`):**
  - Unloaded divider (`4.7 kΩ` / `6.8 kΩ`): $V_{th} = 2.96\text{ V}$ (`3.10 V` at `+5.25 V`), $R_{th} = 2.78\text{ k}\Omega$.
  - Loaded `PWM_IP`: $I_B = \frac{2.957 - 0.7}{2.779\text{k} + 2.2\text{k}} = 0.453\text{ mA} \implies V_{\text{PWM-IP}} = 0.7 + 0.453\text{ mA} \times 2.2\text{ k}\Omega = \mathbf{1.70\text{ V}}$ (`1.76 V` at `+5.25 V`).
  - Available collector current (`BC547` min $h_{FE} = 110$): $49.8\text{ mA} \gg 12\text{ mA}$ (`12 V / 1 kΩ`).

---

## 3. Datasheet & Footprint Verification
- **Important Note:** In this environment, binary PDF files could not be opened directly; checks used KiCad library metadata and web-search datasheet summaries.
- **`Q3` (`FQP27P06`):** `TO-220-3_Vertical` (`2.54 mm` pitch, `1.10 mm` drill; nominal lead `0.91 mm` diagonal fits cleanly, `1.17 mm` max-tolerance diagonal could be tight). Pinout `1=G, 2=D, 3=S` matches schematic nets `/GND, /+12V_FUSED, /+12V_PROT`.
- **`F1` (`Bourns MF-RHT050`):** Dedicated `Fuse:Fuse_Bourns_MF-RHT050` footprint matches `5.10 × 1.20 mm` offset leads; `0.51 mm` (24 AWG) lead wire fits `0.71 mm` drill with `0.20 mm` clearance.
- **`Q1` (`CSZ44V`):** No official primary PDF could be opened (`Datasheet: ~` in custom library); `60 V, 55 A, R_DS(on) ≤ 10 mΩ, TO-220AB` (`1=G, 2=D, 3=S`) comes from indexed third-party summaries, KiCad metadata, and the verified V1 board.

---

## 4. Layout, Single-Sided Routing & Review Adjustments
- **Board Enlargement (`60.0 × 110.0 mm` $\rightarrow$ `60.0 × 136.0 mm`):** Required to place `3 × 8` vertical `240 Ω` resistors cleanly inline under each bank (`+17.2 mm`) and the `F1, Q3, C1, C2, R7` input/protection stage (`+8.8 mm`) while staying 100% single-sided on `B.Cu`.
- **Zero-Jumper `B.Cu` Tricks:** `R7` (`P10.16 mm`, `rot=-90°`) spans vertically on `F.Cu` over the horizontal `+12V_IN` trace (`y = 126.0`), and `+12V_IN` loops above `J1.4` (`y = 109.6`) down `x = 44.2 mm` under `R6`.
- **Lower `GND` Routing (Trace-Only, Matching V1):** Replaced the earlier lower `B.Cu` `GND` copper pour with discrete wide (`1.5–1.8 mm`) `GND` traces and 45°-mitered corners across all lower-section nets (`0` zones, `0` vias) for clean single-sided home etching and clear trace visibility.
- **Silkscreen & 3D Model Pass:** `J1` pin labels (`GND, +5V, +12V, PWM` at `y = 108.5`) match pads `1–4`; moved `R6` reference text to `(33.2, 115.9)` to clear `R7` Pad 1 (`39.5, 119.5`); exposed individual component values on `F.Silkscreen` (`0` silkscreen overlap/clipping DRC warnings) while keeping `D1–D96` ref/value texts hidden on `F.Silkscreen`. Added custom color-coded `.wrl` 3D models for `F1` (`Fuse_Bourns_MF-RHT050.wrl`), `R7` (`6.8 kΩ`: Blue-Grey-Red-Gold), `R4` (`4.7 kΩ`: Yellow-Violet-Red-Gold), and `R101–R308` (`240 Ω`: Red-Yellow-Brown-Gold).
- **Checks:** `136` footprints, `0` courtyard overlaps, `0` `F.Cu` traces, `0` vias. *(Final post-edit ERC/DRC & export regeneration run in Task 6.)*
