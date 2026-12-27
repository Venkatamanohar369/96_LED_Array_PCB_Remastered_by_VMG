# Component Connections & Assembly Notes (`96_LED_Array`)

Pin-to-pin net reference and practical assembly notes for the **KiCad 10** V1 single-sided `60 x 110 mm` **96 White LED Array** board ([`original/96_LED_Array.kicad_sch`](./original/96_LED_Array.kicad_sch) / [`original/96_LED_Array.kicad_pcb`](./original/96_LED_Array.kicad_pcb)).

> **Board Overview:** `60.0 x 110.0 mm`, single-sided (`B.Cu` copper routing only; `0` `F.Cu` tracks, `0` vias, `0` copper zones).  
> **Status:** Passes KiCad 10 ERC and DRC with schematic parity (`0` errors, `0` warnings). Documents the May 2025 T-Works fabricated, tested, and working original hardware; ready for physical printing (`original/gerbers/`, `original/96_LED_Array_Schematic.pdf`, and `original/96_LED_Array_B_Cu_1to1_Print.pdf`).

---

## 1. Circuit Operation & Net-by-Net Summary

The board drives **96 white 5 mm LEDs** organized into **24 parallel columns of 4 series LEDs** (`4 x 8 x 3` physical matrix), low-side switched by N-channel MOSFET **`Q1` (`CSZ44V`)** through current-limiting power resistor **`R1` (`10 Ω, 2 W`)**.

- **`/+12V` (12 V LED Array Power & Gate Pull-Up)**
  - `J1.3` (`+12V`) ↔ `R2.1` (`1 kΩ`) ↔ Top LED block anodes `D1–D8.2`, `D33–D40.2`, `D65–D72.2`
  - *Copper:* `1.6–2.0 mm` U-arch over `J1.4` → bottom `2.0 mm` bus → left vertical `2.0 mm` feeder (`1.0 mm` tap to `R2.1`).

- **Intra-Block Series Column Links (`/LED_B1..B3_C1..C8_*`, 72 nets)**
  - Within each of the 3 blocks (`4 rows × 8 columns`), LEDs connect cathode-to-anode down each column (`Row 1.1 → Row 2.2`, `Row 2.1 → Row 3.2`, `Row 3.1 → Row 4.2`).
  - *Copper:* `1.8 mm` vertical `B.Cu` links.

- **`/LED_BUS_B` (Array Cathode Return Bus)**
  - Bottom LED cathodes `D25–D32.1`, `D57–D64.1`, `D89–D96.1` ↔ `R1.2` (`10 Ω, 2 W`)
  - *Copper:* `2.0 mm` horizontal block buses joined down the right edge (`X = 57.50 mm`) straight into `R1.2`.

- **`/Q1_DRAIN` (Low-Side Switched LED Return)**
  - `R1.1` ↔ `Q1.2` (`CSZ44V` Drain)
  - *Copper:* `2.0 mm` mitered trace tapering to `1.8 mm` at `Q1.2`.

- **`/Q1_GATE` (MOSFET Gate Drive / Inverter Output)**
  - `R2.2` (`1 kΩ` to `+12V`) ↔ `R3.1` (`10 kΩ` to `GND`) ↔ `Q2.1` (`BC547` Collector) ↔ `Q1.1` (`CSZ44V` Gate)
  - *Logic:* When `Q2` is OFF (`I/P` LOW or open), `R2`/`R3` pull `Q1` Gate high (~`10.9 V`) → **LEDs ON**. When `I/P` goes HIGH (`5 V` logic), `Q2` turns ON, pulling `Q1` Gate near `0 V` → **LEDs OFF** (inverting PWM control).
  - *Copper:* `1.0 mm` resistor link (`R2.2 → R3.1 → Q2.1`) feeding a `1.6 mm` bus to `Q1.1`.

- **`/PWM_IP` (MCU Brightness Control Input)**
  - `J1.4` (`I/P`) ↔ `R4.1` (`1 kΩ` to `+5V`) ↔ `R5.1` (`2.2 kΩ` to `Q2.2`)
  - *Copper:* `1.0 mm` trace descending inside the `+12V` arch and running parallel along the bottom.

- **`/Q2_BASE` (NPN Driver Base)**
  - `R5.2` (`2.2 kΩ`) ↔ `Q2.2` (`BC547` Base) — `1.0 mm` trace.

- **`/+5V` (5 V Logic & Power Indicator Supply)**
  - `J1.2` (`+5V`) ↔ `R6.1` (`1 kΩ`) ↔ `R4.2` (`1 kΩ` pull-up on `I/P`)
  - *Copper:* `1.0 mm` drop from `J1.2` to `R6.1`, routing below the `/GND` island to `R4.2`. (`R6` axial body bridges over the `+12V` arch on the top side.)

- **`/PWR_LED_A` (5 V Power Indicator Anode)**
  - `R6.2` (`1 kΩ`) ↔ `D97.2` (Red `PWR_LED` Anode) — `1.0 mm` mitered trace.

- **`/GND` (Common Ground)**
  - `J1.1` (`GND`) ↔ `Q2.3` (`BC547` Emitter) ↔ `R3.2` (`10 kΩ`) ↔ `D97.1` (Red `PWR_LED` Cathode) ↔ `Q1.3` (`CSZ44V` Source)
  - *Copper:* Solid `45°`-beveled `/GND` island (`2.0–2.2 mm`) under `Q2.3`/`R3.2`/`J1.1` → `1.8 mm` bus across `D97.1` to `Q1.3`.

- **No-Connect (Mechanical Only)**
  - `H1.1`, `H2.1` — `3.0 mm` (`0.3 cm`) bottom-corner mounting holes with `4.6 mm` isolated pads (`no_connect`).

---

## 2. Lower-Section Pin-to-Pin Coordinate Table

| Ref | Part / Value | Pin / Pad | Net | Connected To | Board Position (`X, Y` mm) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`J1`** | Header `1x04` (`2.54 mm`) | `1` (`GND`) | `/GND` | `Q2.3`, `R3.2`, `D97.1`, `Q1.3` | `(34.13, 93.70)` |
| **`J1`** | Header `1x04` (`2.54 mm`) | `2` (`+5V`) | `/+5V` | `R6.1`, `R4.2` | `(36.67, 93.70)` |
| **`J1`** | Header `1x04` (`2.54 mm`) | `3` (`+12V`) | `/+12V` | `R2.1`, Array Anodes | `(39.21, 93.70)` |
| **`J1`** | Header `1x04` (`2.54 mm`) | `4` (`I/P`) | `/PWM_IP` | `R4.1`, `R5.1` | `(41.75, 93.70)` |
| **`R1`** | `10 Ω, 2 W` (`DIN0617`) | `1` | `/Q1_DRAIN` | `Q1.2` | `(34.64, 84.10)` |
| **`R1`** | `10 Ω, 2 W` (`DIN0617`) | `2` | `/LED_BUS_B` | `D25–D32.1`, `D57–D64.1`, `D89–D96.1` | `(57.50, 84.10)` |
| **`R2`** | `1 kΩ` (Skin) | `1` / `2` | `/+12V` / `/Q1_GATE` | `J1.3`, Array / `R3.1`, `Q2.1`, `Q1.1` | `(7.20, 84.05)` / `(17.36, 84.05)` |
| **`R3`** | `10 kΩ` (Cyan-Green) | `1` / `2` | `/Q1_GATE` / `/GND` | `R2.2`, `Q2.1`, `Q1.1` / `Q2.3`, `J1.1` | `(20.80, 84.05)` / `(20.80, 94.21)` |
| **`R4`** | `1 kΩ` (Skin) | `1` / `2` | `/PWM_IP` / `/+5V` | `J1.4`, `R5.1` / `J1.2`, `R6.1` | `(7.20, 93.10)` / `(17.36, 93.10)` |
| **`R5`** | `2.2 kΩ` (Sea-Blue) | `1` / `2` | `/PWM_IP` / `/Q2_BASE` | `J1.4`, `R4.1` / `Q2.2` | `(7.20, 88.80)` / `(17.36, 88.80)` |
| **`R6`** | `1 kΩ` (Skin) | `1` / `2` | `/+5V` / `/PWR_LED_A` | `J1.2`, `R4.2` / `D97.2` | `(36.67, 97.20)` / `(46.83, 97.20)` |
| **`Q1`** | `CSZ44V` (`TO-220AB`) | `1 (G)` / `2 (D)` / `3 (S)` | `/Q1_GATE` / `/Q1_DRAIN` / `/GND` | `R2.2,R3.1,Q2.1` / `R1.1` / `D97.1,J1.1` | `(52.10 / 54.64 / 57.28, 94.40)` |
| **`Q2`** | `BC547` (`TO-92`) | `1 (C)` / `2 (B)` / `3 (E)` | `/Q1_GATE` / `/Q2_BASE` / `/GND` | `R2.2,R3.1,Q1.1` / `R5.2` / `R3.2,J1.1` | `(27.60, 86.90)` / `(30.14, 89.44)` / `(27.60, 91.98)` |
| **`D97`** | Red LED (`PWR_LED`) | `1 (K)` / `2 (A)` | `/GND` / `/PWR_LED_A` | `Q1.3`, `J1.1` / `R6.2` | `(51.55, 98.10)` / `(51.55, 100.64)` |
| **`H1, H2`** | `3.0 mm` Mounting Holes | `1` | *No Connect* | Isolated mechanical pads | `(3.40, 106.20)` / `(56.60, 106.20)` |

---

## 3. Practical Assembly & DIY Printing Notes

- **Single-sided soldering:** All components insert from the top (`F.Silkscreen`) side flush to the board and are soldered on the bottom (`B.Cu`) copper layer. Pay attention to LED cathode flat/square-pad polarity (`Pin 1 = K` bottom for `D1–D96`, `Pin 1 = K` top for `D97`).
- **Home / toner-transfer printing:** Use [`original/96_LED_Array_B_Cu_1to1_Print.pdf`](./original/96_LED_Array_B_Cu_1to1_Print.pdf) printed at **Actual Size (100% scale, no fit-to-page)**. It outputs `B.Cu + Edge.Cuts` in high-contrast black & white with actual-size drill guide dots.
- **Commercial PCB fab:** Upload [`original/gerbers/96_LED_Array_Gerbers.zip`](./original/gerbers/96_LED_Array_Gerbers.zip) directly (1.6 mm FR-4, Green soldermask, White silkscreen, 1 oz copper, HASL/ENIG).
- **PWM logic note:** Because `Q2` inverts `I/P`, `0%` PWM duty (or `I/P` disconnected) leaves the LEDs **100% ON**, while `100%` PWM duty (`+5 V`) turns the LEDs **OFF**.
