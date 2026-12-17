# AM Radio Receiver (ERT 729 kHz)

A complete, end-to-end **Amplitude Modulation (AM / Medium Wave) Radio Receiver** designed, simulated in **LTspice**, and laid out for hand-soldering on a **`9.8 × 15.5 cm` (`60 × 38` hole) one-sided perfboard**.

Built for an introductory Electronics & Telecommunications laboratory project and tuned specifically for **ERT Proto Programma (`729 kHz`, Athens, Greece)**, this project demonstrates how raw radio waves in the air are selected, demodulated, pre-amplified, and turned into room-filling audio using discrete passive components and two classic analog ICs (**TL082/TL072** + **LM386**).

![AM Radio Receiver V4 Schematic](design/schematic.svg)

---

## Why This Project Exists

Modern digital radios hide all RF and analog physics inside a single black-box DSP chip. Building an analog AM receiver from scratch exposes every core concept of analog electronics and telecommunications in one tangible circuit:

1. **RF Resonance & Impedance Matching:** Selecting one broadcast station (`729 kHz`) out of the crowded electromagnetic spectrum using an LC resonant tank (`L2` + `C_var`) and transformer coupling (`L1`).
2. **Envelope Detection (Demodulation):** Recovering the low-frequency audio waveform (`~300 Hz – 3.4 kHz`) riding on top of a `729 kHz` radio carrier using a low-threshold Germanium diode (`1N34A`).
3. **Op-Amp Signal Conditioning:** Buffering a high-impedance detector without loading it (`TL082A`), applying clean audio voltage gain (`TL082B`, Gain = `−10`), and properly managing **single-supply virtual-ground biasing (`VREF = +Vs/2`)**.
4. **Audio Power Amplification:** Driving a real low-impedance `8 Ω / 0.5 W` loudspeaker cleanly with an `LM386` power amp (Gain `20 / 200`) while preventing perfboard oscillation and rail collapse.

---

## Signal Chain Overview

```mermaid
flowchart LR
    ANT["Antenna<br/>(Building or 3–10 m wire)"] --> L1L2["RF Transformer<br/>L1 (8t, ~2.9 µH) : L2 (~61t, 170 µH)<br/>+ C_var (10–60 pF) + C_pad (240 pF)"]
    L1L2 --> DET["Envelope Detector<br/>Ge Diode D1 + R1 (47 kΩ)<br/>+ C1 (1000 pF) + C2 (100 nF)"]
    DET --> U1A["Buffer<br/>TL082A (Gain = +1)<br/>Biased at VREF"]
    U1A --> U1B["Pre-Amp<br/>TL082B (Gain = 0 to -10)<br/>R3=1 kΩ, R4=10 kΩ trimmer"]
    U1B --> VOL["DC Block + Volume + LPF<br/>C3 (22 µF) + RV1 (10 kΩ)<br/>+ R6 (10 kΩ) + C4 (2200 pF)"]
    VOL --> U2["Power Amp<br/>LM386 (Gain = 20 / 200)<br/>+ Zobel (C8, R7) + C9 (220 µF)"]
    U2 --> SPK["Speaker<br/>8 Ω / 0.5 W"]
```

---

## Key Hardware Specifications (`main`)

| Parameter | Specification |
| :--- | :--- |
| **Target Broadcast** | **ERT Proto Programma (Athens AM/MW)** — **`f₀ = 729 kHz`** |
| **RF Transformer (`T1`)** | `1.0 × 4.5 cm` ferrite rod, **`L2 ≈ 61 turns (≈ 170 µH)`** + **`L1 = 8 turns (≈ 2.9 µH)`** side-by-side |
| **Tuning Tank** | `C_var = 10–60 pF` trimmer + **required `C_pad = 240 pF`** (alt: `220 pF`) (`C_total ≈ 280.4 pF` at `729 kHz`; tunes `691–754 kHz` with `240 pF` or `714–785 kHz` with `220 pF`) |
| **Pre-Amplifier (`U1`)** | `TL082` / `TL072` dual JFET op-amp (`LM741` used in LTspice) — Buffer (`+1`) + Inverting Amp (`0` to `−10` via `10 kΩ` `R4` trimmer) |
| **Power Amplifier (`U2`)** | `LM386` — Gain `20` (jumper `JP_G` open) or `200` (`JP_G` closed) driving `8 Ω / 0.5 W` speaker |
| **Power Supply** | Single **`10–12 V`** DC input (`9 V` battery min), `GND_PWR (0 V)` + isolated `VREF (+Vs/2)` |
| **Perfboard Layout** | `9.8 × 15.5 cm` (`60 × 38` holes, one-sided, `2.54 mm` grid), **33 parts (opt. `5 mm` `RV2`), 1 top-side jumper (`J1`)**, upright `16 mm` `RV1` |
| **LTspice Simulation** | `10 V` single supply, `729 kHz` AM carrier (`80%` mod @ `1 kHz`), `L2 = 170 µH` / `C_pad = 240 pF` / `C_var = 40 pF`; `Ctrl + L` reports `Vref_dc` (`≈ 5.0 V`), `Vspk_rms`, and `Pspk_mW` |

---

## Repository Structure

```text
Radio/
├── README.md                          # Project overview, specs, and navigation
├── docs/
│   ├── DESIGN_GUIDE.md                # Full component-by-component & engineering design guide
│   └── Radio_instructions.pdf         # Original university laboratory instructions
├── design/                            # Final V4 hardware design files
│   ├── perfboard_layout.html          # Interactive 60x38 perfboard layout (Top & Mirrored Bottom views)
│   ├── schematic.html                 # Printable schematic viewer
│   ├── schematic.svg                  # Standalone vector circuit schematic
│   └── tank_calculator.html           # Interactive LC tank calculator (L2, C_pad, C_stray -> C_var)
└── simulation/                        # LTspice simulation & custom symbols/models
    ├── AM_Radio.asc                   # Verified V4 LTspice schematic (ERT 729 kHz)
    ├── LM386.asy / LM386.sub          # Datasheet-style LM386 triangle symbol + subcircuit
    ├── LM741.ASY / LM741.lib          # LM741 op-amp symbol + National Semiconductor model
    └── potentiometer.asy / .sub       # Custom 3-pin linear potentiometer symbol + model
```

---

## Quick Start

1. **Read the Deep Dive:** Open [docs/DESIGN_GUIDE.md](docs/DESIGN_GUIDE.md) for a plain-English + mathematical explanation of **what every single component does** and **why each engineering choice was made**.
2. **Inspect the Schematic:** Open [design/schematic.html](design/schematic.html) (or [design/schematic.svg](design/schematic.svg)) in any browser to view or print.
3. **Solder the Perfboard:** Open [design/perfboard_layout.html](design/perfboard_layout.html) in a browser — toggle **Top View** and **Mirrored Bottom View**, click any component or wire to highlight its full electrical net, and follow the 4-stage build & test checklist.
4. **Calculate Tank Values:** Open [design/tank_calculator.html](design/tank_calculator.html) in a browser to plug in any measured `L2` (`µH`), `C_pad` (`pF`), and `C_stray` range and immediately see the required `C_var` window, visual trimmer fit gauge, and nearest standard E12/E24 `C_pad` recommendations.
5. **Run the LTspice Simulation:** Open [simulation/AM_Radio.asc](simulation/AM_Radio.asc) in LTspice and click **Run** (all custom `.asy`, `.sub`, and `.lib` files live in `simulation/` so models load automatically). Press **`Ctrl + L`** after running to read `Vref_dc`, `Vspk_rms`, and `Pspk_mW`.

---

## Design Evolution (Git Tags)

Every stage of the engineering iteration is preserved cleanly in Git history:

| Tag | Milestone & Key Engineering Fixes |
| :--- | :--- |
| **`v1`** | Initial perfboard layout matching the PDF schematic (`TL082` + `LM386` + split-rail PSU). |
| **`v2`** | Fixed critical single-supply bug (removed `LM386` load from the `100 kΩ` virtual-ground divider), added anti-oscillation decoupling (`C12`) & `JP_G` gain jumper, realistic `5.08 mm` footprints, and created textbook SVG schematic. |
| **`v3`** | Moved RF tank & detector from `VREF` to **true `0 V` (`GND_PWR`)** for lab oscilloscope/building-antenna safety; swapped Row `A`/`C` to cut wire jumpers down to **just 1 (`J1`)**; fixed `R4` to a flat 4-hole span; upgraded `C1` to `1000 pF` primary; scaled to exact `70 × 38` (`9.7 × 15.7 cm`) board + optional `C_pad`. |
| **`v4`** | Locked in measured coil specs (**`L2 ≈ 61t / ≈ 730 µH`**, **`L1 = 8t`** on `4.2 cm` ferrite rod), ERT **`729 kHz`** target, and LaTeX-style vector tuning equations on the schematic. |
| **`v4.1`** | Synced LTspice simulation to V4 (`729 kHz` carrier, `{Rant}` antenna parameter, `0.05 µs` timestep, custom 3-pin `potentiometer` symbol, datasheet-style `LM386` triangle symbol with zero floating pins) and added full documentation. |
| **`main`** | Updated perfboard to actual `60 × 38` (`9.8 × 15.5 cm`) board, `1.0 × 4.5 cm` ferrite rod, upright `16 mm` `RV1`, and optional `5 mm` `RV2`; corrected tank, schematic, LTspice, and docs to measured **`L2 ≈ 170 µH`** (`L1 ≈ 2.9 µH`) with **required `C_pad = 240 pF`** (alt: `220 pF`) for ERT `729 kHz`. |

*(Switch to any historical revision locally with `git checkout v1` / `v2` / `v3` / `v4` / `v4.1`.)*
