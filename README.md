# 96 White LED Array (12V, KiCad 10)

Single-sided (`B.Cu`) through-hole **96 white 5 mm LED array PCB** (`12 × 8`, `3` banks × `4` series LEDs × `8` parallel strings = `24` strings) driven through an active-low NPN + MOSFET PWM stage (`BC547` + `CSZ44V`) with a `5 V` red power indicator (`D97`).

## Credits
- **Original ([`original/`](./original)):** Designed and built by Venkata Manohar G (May 2025, T-Works Hyderabad).
- **Upgraded ([`upgraded/`](./upgraded)):** V2 by Venkata Manohar G (from May 2025 V1). Built with AI assistance.

> **Status:**
> - **Original ([`original/`](./original)):** Original physical hardware — **printed, tested, and working well** (`12 V` nominal, **`1.835 V`** measured across `R1 = 10 Ω` $\implies$ **`~184 mA`** (`183.5 mA`) total, `~7.65 mA/string`, `~2.54 V/LED`; photos in [`original/photos/`](./original/photos)).
> - **Upgraded ([`upgraded/`](./upgraded)):** **V2 not fabricated or tested.** All V2 current and drop figures are **engineering estimates**, not bench measurements.

![Upgraded 96 LED Array V2 top 3D PCB render](./upgraded/kicad_renders/v2_3d_top.png)

## Original vs. Upgraded

| Feature | Original ([`original/`](./original) — Tested) | Upgraded ([`upgraded/`](./upgraded) — Not Fabricated or Tested) |
|---|---|---|
| **Dimensions & Copper** | `60.0 × 110.0 mm`, single-sided `B.Cu` | `60.0 × 136.0 mm`, single-sided `B.Cu` + lower `GND` pour |
| **Ballast Resistors** | Shared `R1 = 10 Ω, 2 W` | `24 × 240 Ω, 0.25 W` (`R101–R308`, one per string) |
| **Input Protection** | None | `F1` (`500 mA` Bourns `MF-RHT050` PTC) + `Q3` (`FQP27P06` P-MOSFET) |
| **Input Decoupling** | None | `C1` (`100 µF, 25 V`) + `C2` (`100 nF`) on `+12V_PROT` |
| **PWM Pull-Up** | `R4 = 1 kΩ` to `+5V` (`3.66 V` loaded / `5.0 V` unloaded) | `R4 = 4.7 kΩ` + `R7 = 6.8 kΩ` (`1.70 V` loaded / `2.96 V` unloaded) |
| **Est. Drops (`F1` + `Q3`)** | N/A | **Estimate:** `F1` `~84 mV` (`0.48 Ω`) to `~182 mV` (`1.10 Ω`); `Q3` `~10–12 mV` |
| **LED Current** | `183.5 mA` (`7.65 mA/string` measured) | **Estimate:** `~174 mA` (`R_min`) to `~164 mA` (`R_1max` post-trip) |
| **Silkscreen** | `GND, +5V, +12V, I/P` + component values | `GND, +5V, +12V, PWM`, `PWM: ACTIVE LOW`, component values, `NOT FABRICATED OR TESTED` |

## Key Specifications (`upgraded/`)
- **Board Outline:** `60.0 × 136.0 mm`, single-sided `B.Cu` FR-4 (`0` `F.Cu` tracks, `0` vias), `2 × 3.0 mm` corner mounting holes.
- **LED Array (`D1–D96`):** `96` white `5 mm` LEDs in `24` parallel strings of `4` series LEDs, each string ballasted by `240 Ω`.
- **Protection & Filtering:** `F1` (`MF-RHT050`), `Q3` (`FQP27P06` reverse-polarity P-MOSFET), `C1` (`100 µF, 25 V`), `C2` (`100 nF`).
- **Driver & Indicator:** Low-side `Q1` (`CSZ44V`) switched by inverting `Q2` (`BC547`) from `J1` (`GND, +5V, +12V, PWM`), plus `5 V` red `D97`.

## Safety & Design Limits
- **Active-low PWM polarity:** Floating `PWM` or driving `HIGH` turns `Q2` ON and LEDs **OFF**; `LOW (0 V)` turns LEDs **ON**.
- **3.3 V & 5 V controller compatibility (`upgraded/`):** `R4`/`R7` hold open-circuit `PWM_IP` at `1.70 V` (`2.96 V` unloaded), avoiding `5 V` back-feeding on `3.3 V` GPIOs (V1 pulls to `3.66 V` loaded / `5.0 V` unloaded).
- **Unfabricated status:** V2 (`upgraded/`) passes KiCad 10 ERC/DRC but awaits fabrication, fit verification, and bench testing.

## Project Layout

| Path | Contents |
|---|---|
| [`upgraded/`](./upgraded) | Upgraded V2 **KiCad 10** project ([`.kicad_pro`](./upgraded/96_LED_Array_V2.kicad_pro), [schematic PDF](./upgraded/96_LED_Array_V2_Schematic.pdf), [1:1 print](./upgraded/96_LED_Array_V2_B_Cu_1to1_Print.pdf), [`BOM.csv`](./upgraded/BOM.csv), [`gerbers/`](./upgraded/gerbers), [`PCBRecordings.md`](./upgraded/PCBRecordings.md), renders). |
| [`original/`](./original) | Tested V1 **KiCad 10** project ([`original/README.md`](./original/README.md), [`.kicad_pro`](./original/96_LED_Array.kicad_pro), [schematic PDF](./original/96_LED_Array_Schematic.pdf), [1:1 print](./original/96_LED_Array_B_Cu_1to1_Print.pdf), [`BOM.csv`](./original/BOM.csv), [`gerbers/`](./original/gerbers), [`photos/`](./original/photos), renders). |
| [`CONNECTIONS.md`](./CONNECTIONS.md) | Pin-to-pin net table, coordinates, and assembly notes for [`original/`](./original). |

## Related Board
- **R260 Brushed DC Motor Breakout (KiCad 10):** [Venkatamanohar369/R260-motor-pcb-stem](https://github.com/Venkatamanohar369/R260-motor-pcb-stem)
