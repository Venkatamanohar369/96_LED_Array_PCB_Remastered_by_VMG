<div align="center">

# 96 White LED Array (12V, KiCad 10)

**Single-sided (`B.Cu`) through-hole 96 white 5 mm LED array PCB (`12 × 8`, `3` banks × `4` series LEDs × `8` parallel strings) driven by an active-low NPN + MOSFET PWM stage (`BC547` + `CSZ44V`) with a `5 V` red power indicator (`D97`).**

<p>
  <a href="https://github.com/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG/stargazers"><img src="https://img.shields.io/github/stars/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG?style=flat&amp;color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG/network/members"><img src="https://img.shields.io/github/forks/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG?style=flat" alt="GitHub Forks" /></a>
  <a href="https://github.com/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG/issues"><img src="https://img.shields.io/github/issues/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG" alt="Open Issues" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/KiCad_10-Single_Sided_B.Cu-314CB0?logo=kicad&amp;logoColor=white" alt="KiCad 10 Single-Sided B.Cu" />
  <img src="https://img.shields.io/badge/LED_Array-96_White_5mm_(4x8x3)-EAB308" alt="96 White 5mm LEDs" />
  <img src="https://img.shields.io/badge/Supply-12V_Array_%2F_5V_Logic-DC2626" alt="12V Array / 5V Logic" />
  <img src="https://img.shields.io/badge/Original_V1-Tested_%26_Working-16A34A" alt="Original V1 Tested and Working" />
  <img src="https://img.shields.io/badge/Upgraded_V2-ERC%2FDRC_Clean_(Untested)-F59E0B" alt="Upgraded V2 ERC/DRC Clean" />
</p>

<p>
  <a href="./original"><strong>Original V1</strong></a> ·
  <a href="./upgraded"><strong>Upgraded V2</strong></a> ·
  <a href="#original-vs-upgraded"><strong>Comparison</strong></a> ·
  <a href="#key-specifications-upgraded"><strong>Specifications</strong></a> ·
  <a href="#safety--design-limits"><strong>Safety Limits</strong></a> ·
  <a href="#project-layout"><strong>Project Layout</strong></a> ·
  <a href="./CONNECTIONS.md"><strong>Connections</strong></a>
</p>

<img src="./upgraded/kicad_renders/v2_3d_top.png" alt="Upgraded 96 LED Array V2 top 3D PCB render" width="520" />

<br />
<sub><em>Upgraded V2 single-sided 96-LED array render (<code>60.0 × 136.0 mm</code>) — color-coded 3D models &amp; silkscreen component values, unfabricated design.</em></sub>

</div>

---

## Credits & Build Story
- **Original V1 ([`original/`](./original)):** Designed and built by **Venkata Manohar G** — fabricated in **May 2025** at **T-Works** (Raidurgam, Hyderabad, across from T-Hub) with the help of a mutual friend for around **₹470** (~₹470–₹500).
- **Upgraded V2 ([`upgraded/`](./upgraded)):** Designed in KiCad by **Venkata Manohar G** (90% work by Venkata Manohar G; 10% AI used for PCB calculations, improvements, and suggestions).

> **Status:**
> - **Original ([`original/`](./original)):** Original physical hardware — **fabricated, hand-soldered, tested, and working well** (`12 V` nominal, **`1.835 V`** measured across `R1 = 10 Ω` $\implies$ **`~184 mA`** (`183.5 mA`) total, `~7.65 mA/string`, `~2.54 V/LED`; photos in [`original/photos/`](./original/photos)).
> - **Upgraded ([`upgraded/`](./upgraded)):** **V2 not fabricated or tested.** All V2 current and drop figures are **engineering estimates**, not bench measurements.

### How V1 Was Built (May 2025, T-Works Hyderabad)
- **Why I Built It:** I built a custom 96-LED 12 V array PCB to drive 96 white 5 mm LEDs efficiently with PWM brightness control. Instead of wiring 96 LEDs on a messy breadboard or perfboard, I designed a single-sided layout in KiCad arranged into 24 parallel strings of 4 series LEDs, keeping all traces on the bottom copper layer (`B.Cu`) with zero vias for fast, clean, and cost-effective through-hole fabrication.
- **When & Where:** Fabricated in **May 2025** at **T-Works** in Raidurgam, Hyderabad (right across from T-Hub), with the help of a mutual friend. I exported Gerber and drill files from KiCad, submitted them to their PCB prototyping lab, and got the single-sided bare board made for around **₹470** (~₹470–₹500).
- **File Recovery Note:** The original May 2025 KiCad files and Gerbers were lost to Windows corruption. The files here were rebuilt later from the physical board by **Venkata Manohar G**.
- **Fabrication & Assembly (T-Works Bare Board + Home Electronics Lab Soldering):**
  1. **CNC Drilling:** Through-holes for the 96 LEDs, resistors, header, and driver transistors were CNC-drilled at T-Works' PCB prototyping lab.
  2. **Imaging & Chemical Etching:** The single-sided bottom-layer (`B.Cu`) copper pattern was imaged and chemically etched on copper-clad FR-4 to leave smooth tracks and circular pads.
  3. **Solder Mask & Silkscreen:** Insulating green solder mask was applied over `B.Cu` (leaving copper pads exposed) along with white top-side silkscreen labels.
  4. **BOM Sourcing & Home Lab Assembly:** Components were sourced from a distributor using the BOM, then populated from the top and hand-soldered on the bottom pads in my home electronics lab.

## Original vs. Upgraded

| Feature | Original ([`original/`](./original) — Tested) | Upgraded ([`upgraded/`](./upgraded) — Not Fabricated or Tested) |
|---|---|---|
| **Dimensions & Copper** | `60.0 × 110.0 mm`, single-sided `B.Cu` | `60.0 × 136.0 mm`, single-sided `B.Cu` (45°-mitered traces, `0` vias) |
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
