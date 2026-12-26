# 96_LED_Array — 96 White LED Array (12V, KiCad 10)

Single-sided (`B.Cu`) through-hole **96 White LED Array (12V)** PCB designed in KiCad 10. It drives **96 white 5 mm LEDs** (`12 × 8`, arranged as `3` banks × `4` series LEDs × `8` parallel strings = `24` strings) through an active-low NPN + MOSFET PWM stage (`BC547` + `CSZ44V`) with a `5 V` red power indicator (`D97`).

See also: [R260 Motor Breakout PCB (`Venkatamanohar369/R260-motor-pcb-stem`)](https://github.com/Venkatamanohar369/R260-motor-pcb-stem)

## Credits
- **V1 (Root):** Designed and built by Venkata Manohar G (May 2025, T-Works Hyderabad).
- **V2 ([`v2/`](v2/)):** V2 by Venkata Manohar G (from May 2025 V1). Built with AI assistance.

> **Status:**
> - **V1 (Root):** Original physical hardware printed, tested, and working (see [`original/photos/`](./original/photos)).
> - **V2 (`v2/`):** **V2 not fabricated or tested.** All V2 current and drop figures below are **engineering estimates**, not bench measurements.

---

## Measured V1 Result
- **Supply:** `12 V` nominal
- **Measured across `R1` (`10 Ω, 2 W`):** **`1.835 V`** $\implies$ **`~184 mA`** (`183.5 mA`) total LED current (`~7.65 mA` per string average, `~2.54 V` per LED).

---

## V1 vs. V2 Changes & V2 Estimates

| Feature | V1 (Root — Tested) | V2 ([`v2/`](v2/) — **Not Fabricated or Tested**) |
|---|---|---|
| **Dimensions** | `60.0 × 110.0 mm` | `60.0 × 136.0 mm` (`+26.0 mm` height) |
| **Copper Routing** | Single-sided `B.Cu`, `0` vias, `0` zones | Single-sided `B.Cu`, wide traces + lower `GND` copper pour, `0` vias |
| **Ballast Resistors** | Shared `R1 = 10 Ω, 2 W` | `24 × 240 Ω, 0.25 W` (`R101–R308`, one per string) |
| **Input Protection** | None | `F1` (`500 mA` Bourns `MF-RHT050` PTC) + `Q3` (`FQP27P06` P-MOSFET) |
| **Input Decoupling** | None | `C1` (`100 µF, 25 V`) + `C2` (`100 nF`) on `+12V_PROT` |
| **PWM Pull-Up** | `R4 = 1 kΩ` to `+5V` (`3.66 V` loaded / `5.0 V` unloaded) | `R4 = 4.7 kΩ` + `R7 = 6.8 kΩ` (`1.70 V` loaded with `R5/Q2 V_BE=0.7V`, `2.96 V` unloaded; `3.3 V` & `5 V` safe) |
| **Est. Drops (`F1` + `Q3`)** | N/A | **Estimate:** `F1` `~84 mV` (`0.48 Ω` min) to `~182 mV` (`1.10 Ω` post-trip max); `Q3` `~10–12 mV` |
| **Est. V2 LED Current** | `183.5 mA` (`7.65 mA/string` measured) | **Estimate:** `~174 mA` total (`~7.25–7.26 mA/string` at `R_min`) to `~164 mA` total (`~6.85 mA/string` post-trip) |
| **Silkscreen** | `GND, +5V, +12V, I/P` | `GND, +5V, +12V, PWM`, `PWM: ACTIVE LOW`, `NOT FABRICATED OR TESTED` |

---

## Project Layout

| Path | Description |
|---|---|
| [`96_LED_Array.kicad_pro`](./96_LED_Array.kicad_pro), [`gerbers/`](./gerbers), [`BOM.csv`](./BOM.csv) | **V1** KiCad 10 project, Gerbers, Excellon drills, [schematic PDF](./96_LED_Array_Schematic.pdf), [1:1 print](./96_LED_Array_B_Cu_1to1_Print.pdf), [`CONNECTIONS.md`](./CONNECTIONS.md), [`kicad_renders/`](./kicad_renders), [`original/photos/`](./original/photos). |
| [`v2/`](./v2) | **V2** KiCad 10 project, Gerbers (`96_LED_Array_V2_Gerbers.zip`), [`v2/BOM.csv`](./v2/BOM.csv), [V2 schematic PDF](./v2/96_LED_Array_V2_Schematic.pdf), [V2 1:1 print](./v2/96_LED_Array_V2_B_Cu_1to1_Print.pdf), [`v2/README.md`](./v2/README.md), [`v2/PCBRecordings.md`](./v2/PCBRecordings.md), [`v2/kicad_renders/`](./v2/kicad_renders). |
