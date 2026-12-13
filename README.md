# AM Radio Receiver Project (ERT 729 kHz)

Complete LTspice simulation, circuit schematic, and verified perfboard soldering layout for an AM (Medium Wave) radio receiver using a **TL082/TL072** pre-amplifier and an **LM386** audio power amplifier.

## Repository Structure

```text
Radio/
├── README.md                  # Project overview & quick links
├── design/                    # Latest (v4) perfboard layout & circuit schematic
│   ├── perfboard_layout.html
│   ├── schematic.html
│   └── schematic.svg
├── simulation/                # LTspice schematic + custom IC & potentiometer models
│   ├── AM_Radio.asc
│   ├── LM386.asy / LM386.sub
│   ├── LM741.ASY / LM741.lib
│   └── potentiometer.asy / potentiometer.sub
└── docs/
    └── Radio_instructions.pdf # Original lab assignment instructions
```

> Previous design revisions (`v1`, `v2`, `v3`) are preserved in Git commit history and tagged (`git checkout v1` / `v2` / `v3` / `v4`).

## Latest Build Specs (`v4`)
- **Target Station:** ERT Proto Programma (Athens AM/MW), **`f₀ = 729 kHz`**
- **Perfboard:** `9.7 × 15.7 cm` (`70 × 38` holes, 2.54 mm grid), **33 parts, 1 top-side jumper (`J1`)**, all resistors flat (`≥ 4 holes`)
- **RF Transformer:** `4.2 cm` ferrite rod, **`L2 ≈ 61 turns (≈ 730 µH)`** + **`L1 = 8 turns`** side-by-side, tuned with `10–60 pF` trimmer (`C_var`) + optional `22/33 pF` (`C_pad`)
- **Power Supply:** Single **`10–12 V`** DC input (`9 V` battery min), with RF & `LM386` on true `0 V` (`GND_PWR`) and isolated `VREF (+Vs/2)` for `TL082` biasing
- **Audio Output:** `LM386` (Gain `20 / 200` selectable via `JP_G`) driving an `8 Ω / 0.5 W` speaker

## Quick Start
1. **Schematic:** Open `design/schematic.html` (or `design/schematic.svg`) in your browser.
2. **Perfboard Soldering Guide:** Open `design/perfboard_layout.html` — toggle between **Top View** and **Mirrored Bottom View** and click any component or net to inspect coordinates.
3. **LTspice Simulation:** Open `simulation/AM_Radio.asc` in LTspice (all `.asy`, `.lib`, and `.sub` files are kept together in `simulation/` so models load automatically).
