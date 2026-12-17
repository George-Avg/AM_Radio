# AM Radio Receiver — Complete Engineering & Design Guide

This document explains **what this AM radio project does**, **what every single component is responsible for**, **why specific design decisions and values were chosen**, how the **LTspice simulation** works, and how to **build and verify the hardware** on a perfboard.

---

## 1. The Point of the Project & How AM Radio Works

An **AM (Amplitude Modulation)** radio transmitter sends audio (speech or music, `~300 Hz – 4 kHz`) over long distances by multiplying it onto a high-frequency radio-frequency (RF) **carrier wave** — in our case, **ERT Proto Programma in Athens at $f_0 = 729\text{ kHz}$**:

$$v_{\text{AM}}(t) = A_c \bigl(1 + m \sin(2\pi f_m t)\bigr) \sin(2\pi f_c t)$$

- $f_c = 729\text{ kHz}$: the fast RF carrier wave that radiates efficiently from the transmitting tower.
- $f_m$: the slow audio wave (`~300 Hz – 4 kHz`, simulated as `1 kHz` in LTspice).
- $m$: modulation index (typically `0.5 – 0.8`, i.e., `50% – 80%` modulation depth).

Notice that the **outline ("envelope")** of the fast `729 kHz` wave literally traces the shape of the audio signal. This receiver is a **passive-tuned envelope-detector AM radio with active audio amplification**, broken into **5 clean functional stages**:

1. **RF Resonant Tank & Transformer (`L1`, `L2`, `C_var`, `C_pad`)** — selects `729 kHz`, rejects other stations, isolates the antenna, and steps up the tiny RF voltage.
2. **Envelope Detector (`D1`, `R1`, `C1`, `C2`)** — strips away the `729 kHz` carrier and recovers the `~1 kHz` audio envelope.
3. **Dual-Stage Pre-Amplifier (`U1: TL082A + TL082B`)** — buffers the high-impedance detector without loading it (`+1×`) and amplifies the weak audio signal (`−10×`).
4. **Volume Control, RF Filter & Power Amplifier (`C3`, `RV1`, `R6`, `C4`, `U2: LM386`)** — strips the op-amp DC offset, adjusts volume, removes residual RF, and drives a real `8 Ω / 0.5 W` speaker (`20×` or `200×` gain).
5. **Single-Supply Power & Isolated `VREF` Rail Splitter (`R8`, `RV2`, `R9`, `C10`, `C11`)** — lets the entire radio run off **one single `10–12 V` DC supply** (or `9 V` battery) without crashing or shorting on the lab bench.

---

## 2. Component-by-Component Reference

### Stage 1 — RF Front-End & Tuning Tank (`Cols 2–12` on Perfboard)

| Ref | Value (Alternatives) | What It Does & Why This Value Was Chosen |
| :--- | :--- | :--- |
| **`J_ANT`** | 2-pin terminal / wire loops | Connects the external wire or building rooftop antenna to `L1` and its return to **true `0 V` (`GND_PWR`)**. |
| **`L1`** | **`8 turns`** (`≈ 2.9 µH`, on `1.0 × 4.5 cm` ferrite rod, side-by-side next to `L2`) | **Primary antenna coupling coil.** Transfers energy magnetically into `L2` while isolating the tank from antenna damping and stray capacitance (explained in Section 3.1). With `L2 ≈ 170 µH`, $L_1 \approx 170\ \mu\text{H} \times (8/61)^2 \approx 2.9\ \mu\text{H}$ (`X_L1 ≈ 13.4 Ω` at `729 kHz`) — `8 turns` hits the sweet spot for peak voltage gain on both a `50 Ω` lab generator (`~8.5×`) and a `500 Ω` building/wire antenna (`~2.9×`), so no rewinding is needed. |
| **`L2`** | **`~61 turns`** (measured **`≈ 170 µH`** on `1.0 × 4.5 cm` ferrite rod) | **Secondary resonant inductor & built-in magnetic antenna.** Forms the parallel LC tank with `C_var + C_pad` (selecting `729 kHz`) AND acts as the step-up secondary winding ($n = N_2 / N_1 \approx 61/8 \approx 7.6\times$). Its bottom (cold) end sits next to `L1` and connects to `0 V`. |
| **`C_var`** | **`10–60 pF`** (purple trimmer) | **Station fine-tuning capacitor.** Together with `L2` (`170 µH`) and `C_pad`, sets the resonant frequency:<br>$$f_0 = \frac{1}{2\pi\sqrt{L_2 \cdot C_{\text{total}}}} \implies C_{\text{total}} = \frac{1}{(2\pi f_0)^2 L_2}$$<br>For `729 kHz` and `170 µH`, **$C_{\text{total}} \approx 280.4\text{ pF}$**. Because `C_var` (`10–60 pF`) + `~12 pF` stray capacitance only reaches `22–72 pF` (`1.44–2.60 MHz`), a fixed **`C_pad`** in parallel is **required** to bring the band down to `729 kHz`. |
| **`C_pad`** | **`240 pF`** *(alt: **`220 pF`**; **REQUIRED**)* | **Fixed parallel padding capacitor** (C0G/NP0 ceramic or silver-mica). Soldered directly in parallel with `C_var` so the `170 µH` tank resonates at `729 kHz` (assuming `~12 pF` stray capacitance):<br>• **`240 pF`** (ideal E24, or `2×120 pF` / `220 pF + 22 pF` in parallel): tunes **`691–754 kHz`**, landing ERT `729 kHz` dead-center at **`C_var ≈ 28 pF`**.<br>• **`220 pF`** (common E12): tunes **`714–785 kHz`**, landing ERT `729 kHz` cleanly at **`C_var ≈ 48 pF`**.<br>• **Avoid `270 pF`**: tunes `660–714 kHz` and misses `729 kHz` too low. |

---

### Stage 2 — Envelope Detector (`Cols 14–18` on Perfboard)

| Ref | Value (Alternatives) | What It Does & Why This Value Was Chosen |
| :--- | :--- | :--- |
| **`D1`** | **`1N34A` / `OA90`** (Germanium diode) | **Half-wave RF rectifier.** Passes only the positive half-cycles of the `729 kHz` RF wave. **Must be Germanium** (or low-Vf Schottky) because Germanium turns on at **`~0.2–0.3 V`**, whereas a silicon diode (`1N4148` / `1N4007`) needs `~0.7 V` and would block weak radio stations completely. |
| **`R1`** | **`47 kΩ`** | **Detector discharge (load) resistor.** Lets `C1` discharge smoothly as the AM envelope falls. High enough (`47 kΩ`) so it doesn't heavily load down the `L2`/`C_var` resonant tank (preserving tuning selectivity). |
| **`C1`** | **`1000 pF`** *(alt: `2200 pF`)* | **RF smoothing / bypass capacitor.** Holds the peak voltage between `729 kHz` cycles while letting the slow audio envelope pass. With `R1 = 47 kΩ`, `1000 pF` gives $f_c = \frac{1}{2\pi R_1 C_1} \approx \mathbf{3.4\text{ kHz}}$ (crisp AM voice without diagonal clipping, while still rejecting `729 kHz` by `>46 dB`). Using `2200 pF` drops $f_c$ to `1.54 kHz` (slightly darker/muffled highs, still works). |
| **`C2`** | **`100 nF`** | **DC-blocking coupling capacitor.** Strips off the DC voltage produced by the diode detector and **electrically isolates the `0 V`-referenced RF stage from the `+Vs/2`-referenced (`VREF`) `TL082` pre-amp**. High-pass cutoff with `R2 = 47 kΩ` is $f_{hp} \approx 34\text{ Hz}$ (passes all voice/music). |

---

### Stage 3 — Dual-Stage Audio Pre-Amplifier (`Cols 19–34` on Perfboard)

| Ref | Value (Alternatives) | What It Does & Why This Value Was Chosen |
| :--- | :--- | :--- |
| **`R2`** | **`47 kΩ`** | **DC bias resistor for `TL082A` Pin 3.** Ties the non-inverting input cleanly to **`VREF` (`+Vs/2`)** so the audio signal sits right in the middle of the op-amp's `0 V` to `+Vs` supply range. |
| **`U1` (`TL082A`)** | `TL082` / `TL072` Pins 1, 2, 3 (`LM741` in LTspice) | **Unity-gain voltage buffer (`Gain = +1`).** Because `Pin 2` (`−`) is shorted directly to `Pin 1` (`OUT`), it presents an ultra-high input impedance (`~10¹² Ω` on `TL082` JFET inputs) so the next inverting stage (`1 kΩ` input resistor `R3`) **never loads down the delicate diode detector**. |
| **`R3`** | **`1 kΩ`** | **Input resistor for `TL082B`.** Sets the inverting stage's input resistance and, together with `R4`, sets the pre-amp voltage gain. Mounted horizontally on the perfboard (`4` holes = `10.16 mm`) so its body naturally jumps over traces underneath. |
| **`R4`** | **`10 kΩ` trimmer** *(alt: fixed `10 kΩ` resistor)* | **Adjustable feedback trimmer for `TL082B`** (wired as a 2-terminal variable resistor: wiper + one outer pin tied together). Smoothly sets Stage 2 inverting gain from `0` up to `−10`:<br>$$A_v = -\frac{R_4}{R_3} = -\frac{0\text{–}10\text{ k}\Omega}{1\text{ k}\Omega} = 0\text{ to }-10\quad(\text{up to }20\text{ dB})$$<br>Great for dialing back strong rooftop-antenna signals before they can clip `TL082B`. |
| **`R5`** | **`47 kΩ`** | **DC reference resistor for `TL082B` Pin 5.** Biases `Pin 5` (`+`) to **`VREF` (`+Vs/2`)** (also balances input bias currents if an `LM741` is used). Its `6`-hole (`15.2 mm`) body naturally bridges over the `0 V` Row `R21` bus to reach Row `R23` (`VREF`). |
| **`U1` (`TL082B`)** | `TL082` / `TL072` Pins 5, 6, 7 (Power: Pin 8 `+Vs`, Pin 4 `0 V`) | **Inverting audio amplifier (`Gain = −10`).** Amplifies millivolt-level audio from the buffer up to hundreds of millivolts before volume control. Output Pin 7 swings symmetrically around **`VREF` (`+5 V` on a `10 V` supply)**. |
| **`C3`** | **`22 µF`** electrolytic (`+` on `TL082` Pin 7) | **Inter-stage DC-blocking capacitor.** Completely removes the `+Vs/2` DC offset sitting on `TL082` Pin 7 so the volume pot (`RV1`) and `LM386` receive pure AC audio centered at **`0 V` (`GND_PWR`)**. Polarity (`+` on Pin 7, `−` on `RV1`) is always forward-biased (`+5 V → 0 V`). |
| **`RV1`** | **`10 kΩ` potentiometer** *(upright `16 mm` `R16148` THT; opt: Log `A10K`)* | **Audio volume control.** Acts as an adjustable voltage divider referenced to **`0 V` (`GND_PWR`)**, matching the `LM386`'s `0 V`-referenced input (`±0.4 V` max input spec). Solder upright along `Row R18` (`C29=CCW/GND`, `C31=WIPER`, `C33=CW+/TOP`) with the **shaft pointing DOWN** toward the bottom of the board so turning **clockwise increases volume**. |

---

### Stage 4 — Audio Power Amplifier & Speaker (`Cols 35–47` on Perfboard)

| Ref | Value (Alternatives) | What It Does & Why This Value Was Chosen |
| :--- | :--- | :--- |
| **`R6`, `C4`** | **`10 kΩ` + `2200 pF`** *(alt: `1000 pF`)* | **Secondary RF low-pass filter** ($f_c = \frac{1}{2\pi \cdot 10\text{k} \cdot 2.2\text{n}} \approx 7.2\text{ kHz}$). Stops any stray `729 kHz` RF picked up by the volume pot wires from entering the high-gain `LM386` and causing oscillation. `R6` lies horizontally across `5` holes, bridging over `LM386` Pin 2 (`0 V`). |
| **`U2` (`LM386`)** | `LM386N-1` / `N-3` / `N-4` (DIP-8) | **Low-voltage audio power amplifier.** Designed specifically to drive `8 Ω` speakers directly from a single `4–12 V` supply. Output Pin 5 automatically self-centers at `+Vs/2`. |
| **`C5` & `JP_G`** | **`10 µF`** *(alt: `4.7–100 µF`, e.g., `15 µF`)* + **2-pin jumper** | **Gain-setting capacitor (`+` to Pin 1, `−` to Pin 8 via `JP_G`).** AC-shorts the `LM386`'s internal `1.35 kΩ` gain resistor to raise gain from **`20` (`26 dB`, `JP_G` open)** to **`200` (`46 dB`, `JP_G` closed)**. Changing capacitance (`10 µF` vs `15 µF`) does **not** change the `200×` gain — only the low bass cutoff (`~106 Hz` vs `~71 Hz`). Leaving `JP_G` open makes initial perfboard testing rock-solid before enabling full Gain = `200`. |
| **`C6`** | **`10 µF`** *(alt: `1 µF` — `100 µF`, or omit on clean supply)* | **Pin 7 power-supply bypass cap (`+` to Pin 7, `−` to `0 V`).** Filters power-supply ripple/hum from the `LM386`'s internal bias divider. |
| **`C7`** | **`0.05 µF`** (`47 nF` ceramic) | **High-frequency supply decoupling** placed right next to `LM386` Pin 6 (`+Vs` to `0 V`). Ceramic capacitors have ultra-low inductance and kill high-frequency RF/oscillation spikes. |
| **`C12`** | **`100 µF`** electrolytic *(optional — mainly for 9 V battery)* | **Local low-frequency bulk reservoir cap** (`+Vs` to `0 V` right at `LM386`). When driving speaker peaks on a battery (which has high internal resistance), `C12` supplies sudden current bursts so the supply voltage doesn't dip and cause **"motorboating"** (*putt-putt-putt* oscillation). |
| **`C8`, `R7`** | **`0.05 µF` (`47 nF`) + `10 Ω`** | **Zobel stability network** from `LM386` Pin 5 to `0 V`. Speakers are inductive (their impedance rises at high frequencies), which can make the `LM386` oscillate ultrasonically. At high frequencies `C8` shorts `R7` (`10 Ω`) across the output, keeping the amplifier unconditionally stable. |
| **`C9`** | **`220 µF`** *(orig. PDF `250 µF`)* | **Speaker DC-blocking capacitor (`+` to Pin 5, `−` to Speaker).** Blocks the `+Vs/2` (`+5 V`) DC voltage on Pin 5 so DC current cannot burn out the `8 Ω` voice coil. High-pass cutoff into `8 Ω` is $f_{hp} = \frac{1}{2\pi \cdot 8\ \Omega \cdot 220\ \mu\text{F}} \approx \mathbf{90\text{ Hz}}$ — ideal for a small `0.5 W` radio speaker. |
| **`SPK`** | **`8 Ω / 0.5 W`** loudspeaker | Converts the amplified AC audio power into clean room-filling sound (well within the `500 mW` speaker rating). |

---

### Stage 5 — Single-Supply Power & Isolated `VREF` Rail Splitter (`Cols 50–56` on Perfboard)

| Ref | Value (Alternatives) | What It Does & Why This Value Was Chosen |
| :--- | :--- | :--- |
| **`J_PWR`** | **`10–12 V` DC IN** (`9 V` battery min) | Single DC power input (`+` to `+Vs`, `−` to `0 V GND_PWR`). |
| **`R8`, `RV2`, `R9`** | **`100 kΩ` + optional `5 mm` `10 kΩ` trimmer + `100 kΩ`** | **Half-supply voltage divider** creating **`VREF = +Vs/2`** (`+5.0 V` on `10 V`, `+6.0 V` on `12 V`) while drawing only `~50 µA` of quiescent current. **`RV2` is optional** (`5 mm` `RM065` footprint at `R11-C50 / R13-C50 / R12-C51`): omit it and simply bridge `R11-C50 → R13-C50` and `R12-C50 → R12-C51` to join `R8` and `R9` directly (even worst-case `5%` resistors keep `VREF` within `±0.25 V`, with zero impact on `TL082` audio). |
| **`C10`, `C11`** | **`2 × 100 µF`** *(alt: `220 µF`)* | **Virtual-ground AC stiffness capacitors.** Hold `VREF` rock-steady (`0 Ω` AC impedance to both `+Vs` and `0 V` at audio frequencies) so the two `TL082` op-amp stages never cross-talk through their bias network. |

---

## 3. Why It Was Designed This Way (Key Engineering Decisions)

### 3.1 Why Use a Two-Winding Ferrite-Rod RF Transformer (`L1 = 8t`, `L2 ≈ 61t`)?
The `L1`/`L2` ferrite-rod assembly pulls **six simultaneous jobs** in this receiver:

1. **Forms the RLC resonant band-pass filter (`L2` + `C_var` + `C_pad`):** `L2` (`≈ 170 µH`) pairs with `C_var` (`10–60 pF`) and required `C_pad` (`240 pF`, alt `220 pF`) to create the parallel RLC resonant tank (`C_total ≈ 280.4 pF`) that selects **`729 kHz`** ($f_0 = \frac{1}{2\pi\sqrt{L_2 C_{\text{total}}}}$) and rejects neighboring stations.
2. **Impedance matching (preserves selectivity / $Q$):** In a parallel RLC tank, sharpness is $Q = R_p / (\omega_0 L_2)$ and tuning bandwidth is $\Delta f = f_0 / Q$. At `729 kHz`, $\omega_0 L_2 \approx 779\ \Omega$ — which actually means `R1 = 47 kΩ` loads the tank **`4.3×` less** than a `730 µH` coil, giving an even sharper, cleaner resonant peak! A low-impedance antenna (`50–500 Ω`) wired directly across `L2` would still drag $R_p$ down and flatten the peak completely. Through `L1` ($n = N_2 / N_1 \approx 61/8 \approx 7.6$), the antenna's impedance reflects across `L2` scaled by **$n^2 \approx 58\times$** (`50 Ω` reflects to `~2.9 kΩ`, `500 Ω` to `~29 kΩ`), hitting peak RF voltage gain (`~8.5×` on `50 Ω`, `~2.9×` on `500 Ω`) while keeping selectivity sharp.
3. **Passive RF voltage step-up (before the diode):** Because there is no active RF amplifier before `D1`, the germanium diode needs as much RF voltage as possible to turn on cleanly (`~0.2–0.3 V`). `L1 → L2` acts as a step-up transformer ($n \approx 7.6\times$) on top of the tank's resonant $Q$ boost.
4. **Isolates stray antenna capacitance (stable tuning):** A long wire or building antenna adds `50–300 pF` of unpredictable capacitance — bigger than your whole `10–60 pF` trimmer. Through `L1`, that capacitance reflects into `L2` **divided by $n^2 \approx 58\times$** (`100 pF` looks like only `~1.7 pF`), keeping tuning steady across different antennas — especially on a **building rooftop antenna**.
5. **DC & static-discharge isolation:** Because `L1` and `L2` couple only magnetically (no direct wire connection), `L1` gives outdoor static charges and `50 Hz` pickup a safe DC path straight to `0 V` (`GND_PWR`) instead of hitting `D1` or `TL082`.
6. **Built-in backup magnetic antenna (open ferrite rod):** Unlike a closed toroidal or pot core (which traps magnetic flux inside itself and blocks external waves), an **open ferrite rod** concentrates passing `729 kHz` magnetic radio waves through `L2`, letting the radio work even with `J_ANT` unplugged. *(Trade-off: an open rod can also pick up nearby indoor magnetic noise from laptop chargers, switching PSUs, or monitors—keep the board away from them when testing.)*

### 3.2 Why `LM386` Must NOT Share the `100 kΩ` Virtual Ground (`v1` → `v2` Critical Fix)
In the original textbook diagram, the pre-amp runs on split rails (`±Vs2`) and the `LM386` runs on a single supply (`Vs1` to `GND`). If you try to power everything from **one single `12 V` supply** using the `100 kΩ` rail splitter and wire the `LM386` between `+Vs2` and virtual `GND`:
- The `LM386` draws `4–8 mA` quiescent current and `100–350 mA` speaker peaks into its `GND` pin.
- Returning even `4 mA` through the `100 kΩ` lower splitter resistor (`R9`) tries to create $4\text{ mA} \times 100\text{ k}\Omega = 400\text{ V}$ — instantly yanking virtual `GND` all the way to `+Vs` and killing the radio!

**Our v2–v4 Solution (Zero Extra ICs):**
- The **`LM386`** (and `RV1`, `C4`, `C6`, `C7`, `C12`, `R7`, `SPK`) connects **directly across `+Vs` and true `0 V` (`GND_PWR`)**, so all heavy speaker current returns straight to the power supply negative terminal.
- The **`TL082`** ALSO connects its power pins directly to **`+Vs` (Pin 8)** and **`0 V` (Pin 4)**, while ONLY its high-impedance input bias resistors (`R2`, `R5`) connect to **`VREF` (`+Vs/2`)**. Because `TL082` inputs draw virtually zero DC current (`pA`), `VREF` stays locked at **exact `+Vs/2`** (`4.994 V` in LTspice!).
- **`C3` (`22 µF`)** cleanly blocks the `+Vs/2` DC offset between `TL082` Pin 7 and the `0 V`-referenced `RV1` / `LM386`.

### 3.3 Why the RF Tank & Detector Return to True `0 V` (`v2` → `v3` Lab-Safety Fix)
In v2, the RF tank and detector returned to `VREF (+Vs/2)`. That created a hidden lab hazard: if you attach a **grounded building antenna**, **oscilloscope ground clip**, or **RF signal generator** to `J_ANT`, you accidentally short `VREF (+5..6 V)` straight to `0 V`!
- Because **`C2` (`100 nF`)** already DC-blocks the detector from `TL082A` Pin 3, moving `J_ANT`, `L1`, `L2`, `C_var`, `C_pad`, `R1`, and `C1` onto **true `0 V` (`GND_PWR`)** eliminates the short-circuit trap, shortens the RF ground path, and removes the long `VREF` wire underneath the noisy `LM386`.

### 3.4 Why `10–12 V` Supply (`10 V` Recommended on Bench, `9 V` Battery OK)?
- Classic **`TL082`** and **`LM741`** datasheets specify a minimum recommended supply of **`±5 V` (`10 V` total)**.
- **`LM386N-1/N-3`** specifies a maximum operating supply of **`12 V`** (at `12 V` into `8 Ω`, continuous max sine-wave internal dissipation is `~0.9 W`; at `10 V` it drops by ~30% to `~0.63 W`, and normal speech/music is only `~0.2–0.4 W` — lukewarm and completely safe for a `0.5 W` speaker).
- Therefore, **`10 V`** on an adjustable bench supply is the exact sweet spot satisfying both datasheets simultaneously, while **`12 V`** fixed supplies and fresh **`9 V` batteries** (`±4.5 V`) also work reliably in practice.

### 3.5 Perfboard Layout Optimizations (Only 1 Wire Jumper!)
- **U-shaped `0 V` (`GND_PWR`) perimeter** on Row `R3` (top) → Col `56` (right edge) → Row `R21` (full-width bottom), with `+Vs` just inside on Row `R5`: puts `LM386` Pin 6, `C7`, `C12`, `R8`, and `C10` directly onto `+Vs` and `0 V` with **zero jumpers**.
- **Horizontal/bridging resistor spans (`≥ 4 holes / 10.16 mm`)**: every single resistor (`R1`–`R9`) lies completely flat, and `R2`, `R3`, `R5`, `R6` use their own insulated bodies to hop over traces underneath — leaving **only ONE top-side wire jumper (`J1: R19-C51 → R23-C51`)** on the entire board!

---

## 4. LTspice Simulation Guide (`simulation/AM_Radio.asc`)

The simulation in [simulation/AM_Radio.asc](../simulation/AM_Radio.asc) mirrors the V4 hardware design using custom 3-pin **`potentiometer.asy`/`.sub`** symbols, a datasheet-style **`LM386.asy`** (zero floating pins), and `LM741.ASY`/`LM741.lib`.

### SPICE Directives Explained
- **`.tran 0 25m 20m 0.05u`**: Simulates `25 ms` total, skips saving the first `20 ms` (allowing `C2 · R2 = 4.7 ms` to reach complete DC steady state), and records `20–25 ms` (`5` cycles of `1 kHz` audio) with `0.05 µs` max timestep (`~27` samples per `729 kHz` carrier cycle so narrow diode conduction peaks are never aliased).
- **`K1 L1 L2 0.7`**: Couples `L1` (`2.9 µH`, 8t) and `L2` (`170 µH`, ~61t) with realistic side-by-side ferrite coupling `k = 0.7`.
- **`.param Vs_val=10 Rant=500 Cvar=40p Cpad=240p vol=0.008`**:
  - Change **`Rant=500`** (wire/building antenna) to **`Rant=50`** to model a stiff `50 Ω` lab RF generator.
  - **`Cvar=40p` + `Cpad=240p` = `280 pF`** tunes the `170 µH` tank directly to **ERT `729 kHz`** in LTspice (on the physical perfboard, `~12 pF` of stray capacitance shifts the peak to `Cvar ≈ 28 pF` with `Cpad = 240 pF`, or `Cvar ≈ 48 pF` with `Cpad = 220 pF`).
- **`.model D_1N34A D(...)`**: Models a real Germanium diode (`~0.2–0.3 V` forward drop, `0.5 pF` junction capacitance).
- **`.options cshunt=1p gmin=1e-10 reltol=0.002 trtol=1`**: Prevents ideal-diode timestep stalls inside the `LM741`/`LM386` macro-models while preserving accurate RF peak detection.
- **`.meas` statements** (view via **`Ctrl + L`** after running):
  - `Vref_dc`: confirms exact half-supply (`≈ 5.0 V` on `10 V`)
  - `Vspk_rms`: RMS AC audio voltage across the `8 Ω` speaker
  - `Pspk_mW`: average audio power in mW delivered to the `8 Ω` speaker (adjust `vol` to stay comfortably below the `500 mW` speaker rating and unclipped)
- **`.step param Cvar 10p 60p 10p`** *(commented blue by default)*: Right-click → **SPICE directive** to sweep `C_var` across its full `10–60 pF` range and observe the `729 kHz` resonance peak directly around `40 pF` (with `Cpad = 240p`).

---

## 5. Perfboard Build, Testing & Athens Listening Tips

### Recommended Build Order (Test One Stage at a Time!)
1. **Stage 1 — Power Buses & `VREF` Splitter (Leave ICs OUT of sockets):**
   Solder the `0 V`, `+Vs`, and `VREF` buses, `R8`, `RV2`, `R9`, `C10`, `C11`, and jumper `J1`. Apply `10–12 V` DC and verify with a multimeter (black probe on Row `R21` `0 V`): `VREF` (Row `R23`) = **`+Vs / 2`**.
2. **Stage 2 — `LM386` Power Amplifier:**
   Solder `U2` socket and surrounding parts with `JP_G` **OPEN (Gain = 20)**. Insert `LM386`, connect the `8 Ω / 0.5 W` speaker, power on, and touch Pin 3 (`R14-C40`) with a finger/screwdriver — you should hear a clean `50 Hz` hum. Close `JP_G` to verify Gain = `200`.
3. **Stage 3 — `TL082` Pre-Amplifier:**
   Solder `U1` socket and `R2`, `R3`, `R4`, `R5`, `C3`, `RV1`. Insert `TL082`, power on, verify Pin 1 and Pin 7 sit quietly at `VREF (+Vs/2)`, turn up `RV1`, and touch Pin 3 (`R14-C23`) for loud hum.
4. **Stage 4 — Ferrite Rod & Detector:**
   Zip-tie the `1.0 × 4.5 cm` ferrite rod vertically centered along Col `6` (Cols `4–8`, Rows `R3–R20`). **Scrape the enamel cleanly off all 4 copper wire tips** before soldering (`L2`: `R9-C8` & `R15-C8`; `L1`: `R17-C5` & `R19-C5`). Install `C_var`, **required `C_pad` (`240 pF`, alt `220 pF`)**, `D1` (cathode band down), `R1`, `C1`, and `C2`.

### DIY Connector Tips (No Screw Terminals Needed)
- **Bench Supply:** Bend two stiff leftover component legs into small U-shaped loops soldered onto `R3-C55` (`0 V`) and `R5-C55` (`+Vs`) (or move `0 V` clip to `R21-C56` so bulky alligator clips can't touch).
- **Battery / Speaker Wires:** Weave insulated wire up and down through two unused edge holes (strain relief) before soldering the stripped tip so tugging never peels copper pads off the perfboard.

### Tuning in Athens (Daytime & Nighttime)
- **Primary Daytime & Nighttime Station:** **ERT Proto Programma / ERT News on `729 kHz`** (Agios Stefanos transmitter).
- **Tuning Window & Nighttime Skywave:** With `L2 ≈ 170 µH` and `C_pad = 240 pF` (or `220 pF`), the `10–60 pF` trimmer gives fine, stable tuning across **`~691–754 kHz`** (or **`~714–785 kHz`** with `220 pF`), locked right onto ERT `729 kHz` with nearby nighttime regional channels also reachable. (To explore higher MW stations like `981–1260 kHz`, swap `C_pad` to a smaller value such as `100 pF` or use a `2-pin` socket for `C_pad`.)
- **Noise Reduction:** Keep away from laptop chargers, LED drivers, and routers (or test near a window/balcony on a `9 V` battery). Start with **`RV1` low** when connecting to the building rooftop antenna!
