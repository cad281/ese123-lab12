# ESE 123 Lab 12: USB-C & Final Assembly

**Interactive page:** https://cad281.github.io/ese123-lab12/

All labs: [⌂ Home](https://cad281.github.io/ese123-fall2026/) · [Lab 1: DC Power & Ohm's Law](https://cad281.github.io/ese123-lab1/) · [Lab 2: Digital Multimeter](https://cad281.github.io/ese123-lab2/) · [Lab 3: SPICE & Soldering](https://cad281.github.io/ese123-lab3/) · [Lab 4: Function Generator & Scope](https://cad281.github.io/ese123-lab4/) · [Lab 5: Capacitors & Scope](https://cad281.github.io/ese123-lab5/) · [Lab 6: Operational Amplifiers](https://cad281.github.io/ese123-lab6/) · [Lab 7: Assembly Language & Buzzer](https://cad281.github.io/ese123-lab7/) · [Lab 8: SOS in C](https://cad281.github.io/ese123-lab8/) · [Lab 9: Stopwatch & Timer](https://cad281.github.io/ese123-lab9/) · [Lab 10: Crystal & Clock](https://cad281.github.io/ese123-lab10/) · [Lab 11: ADC & USB Charger](https://cad281.github.io/ese123-lab11/) · [Lab 12: USB-C & Final Assembly](https://cad281.github.io/ese123-lab12/)

A TA-written guide for ESE 123 students: **what** you do in Pre-lab 12 and Lab 12, **why** it works, and **how** to do it step by step. The interactive page flips bits with XOR, shows the CC-line voltages for every cable/device/orientation combination, runs the connect → charge → disconnect loop, turns the PE3 square wave into energy, and walks through the final assembly.

Handouts: [Pre-lab 12 & Lab 12 PDFs, tested code](https://github.com/cad281/ese123-fall2026/tree/main/handouts/lab12)

---

## What this lab is about

| You will… | Using… |
|---|---|
| (Pre-lab) XOR, `measure_cc1/cc2`, `connect()`, a do…while that waits for a device, an AI-written final program | MPLAB / text editor, an AI tool |
| Turn the USB port on only when a device is detected and off when it’s removed | CC1/CC2 on AIN14/AIN15, Q6 |
| Measure one loop’s time and accumulate the charge energy | PE3 toggle, scope +Width |
| Load the final code (AI or tested) | MPLAB, CCI syntax, calibration #defines |
| Install J1, the super capacitor C1 and R17; put it in the case | Fixture, screws, spacers, reflectors |

## Why it matters

- **USB-C** has no “charger end”. Resistors on the CC lines tell each side who is who and how much current is allowed, so power is never applied blindly.
- **XOR** is the standard way to toggle a pin; toggling once per loop turns code timing into something a scope can measure.
- Power × time = **energy**: what your phone’s battery actually stores.

## How to do it, step by step

### Pre-lab

1. `measure_cc1`: like `measure_AVDD` but MUXPOS = 14 and VDD as reference; `measure_cc2`: MUXPOS = 15.
2. `char connect(float cc1, float cc2)`: 1 if 0.7 < cc1 < 1.31, else 2 if cc2 in that window, else 0.
3. do…while: measure and show CC1, delay, measure and show CC2, delay, `while (connect(cc1, cc2) == 0);`
4. Prompt an AI with the schematic, functions.h and your working Lab 8–11 code; describe the clock you want; keep its code, instructions and assumptions. Bring a USB-C cable and a device.

### Detect connect/disconnect (steps 1–14)

1. Copy last week’s project (Projects › Copy…), close the old one, empty `main` except `setup();`.
2. Add `connect`, `measure_cc1`, `measure_cc2` above `main` and your do…while after `setup()`. Both CC lines ≈ 5 V with nothing connected.
3. After the do…while, `PORTC_OUT = 0b00011111;` (port on). Test: LED on when a device is connected.
4. Second do…while while connected: show **power = AVDD × current**. After it, set PORTC bit 5 high (port off). Wrap everything in `while (1)`.

### Energy (steps 15–21)

1. `energy = 0` when the port turns on.
2. Toggle PE3 each pass (`PORTE_OUT ^= 0b00001000;`); scope on **ALR**, manual trigger/timebase, **+Width** = loop time.
3. Each pass: `e_loop = power * loop_time; energy += e_loop;`. On disconnect show `energy/1000`.
4. Demo for the TA; tidy and comment the code.

### Final code (steps 22–36)

- **AI code:** USB LED off with no cable, on with a device, off when removed. Then test the features.
- **Tested code:** enable **Use CCI syntax**; paste `complete_code_functions.h` and `complete_code.c`; choose `bar_graph`/`binary`/`all`; set `AVDD_cal` and `curr_cal` from Lab 11; self-test → “PrESS button”.

### Assembly (steps 37–59)

1. J1 on the back, in the fixture; solder the “center” pin first, then the other off-fixture.
2. Supercap: **long lead → square pad**. R17 = 240 Ω.
3. Spacers: 1″ by the jack; ¾″ with each reflector; #2 screw into the large reflector gently.
4. Remove display film, align the asymmetric holes, four screws + washers, sticker, rubber feet.

## What you should observe and why

| You see… | Because… |
|---|---|
| CC1 and CC2 ≈ 5 V with nothing connected | 22 kΩ pull-ups, no pull-down |
| One CC ≈ 0.94 V with a device | 22 kΩ / 5.1 kΩ divider |
| One CC ≈ 0.2 V with only a powered cable | Cable’s 1 kΩ Ra |
| Port turns on with just an adapter cable | Adapter cables contain a 5.1 kΩ Rd |
| Auto Scale can’t find the ALR signal | Under ~1 Hz is too slow for Auto Scale; set it manually |
| Clock keeps time through a short unplug | Super capacitor holds the supply up |

## Formula sheet

### XOR toggle

```
PORT ^= mask
```

**Use it when:** Flipping chosen pins without touching others (e.g. PE3 once per loop).

**Example:** 0b10100110 ^ 0b00001000 = 0b10101110.

### CC divider with a device

```
V_CC = 5 V × R_d / (R_p + R_d)
```

**Use it when:** Predicting the CC voltage. R_p = 22 kΩ (charger), R_d = 5.1 kΩ (device).

**Example:** 5 × 5.1/27.1 = 0.941 V → device present.

### CC with an active cable

```
V_CC = 5 V × R_a / (R_p + R_a)
```

**Use it when:** The CC line that stops in a powered cable (R_a = 1 kΩ).

**Example:** 5 × 1/23 = 0.217 V → not a device.

### Connection window

```
0.7 V < V_CC < 1.31 V → device
```

**Use it when:** Writing connect(): return 1 for CC1, 2 for CC2, else 0.

**Example:** (0.94, 5.0) → 1; (5.0, 0.22) → 0.

### Charge power

```
P = AVDD × I
```

**Use it when:** What the second do…while displays.

**Example:** 5.06 V × 1.08 A = 5.46 W.

### Energy per loop and total

```
E_loop = P × T_loop
energy = Σ E_loop
```

**Use it when:** Steps 16–19. T_loop = PE3 high time on the scope.

**Example:** 5.46 W × 0.666 s = 3.64 J per pass.

### Energy units

```
1 Wh = 3600 J;  mAh ≈ Wh / V_batt × 1000
```

**Use it when:** Making sense of the energy shown at disconnect.

**Example:** 9 kJ = 2.5 Wh ≈ 650 mAh at 3.85 V.


## Practice questions

**Q1.** What is 0b11001010 ^ 0b00001111?

<details><summary>Show answer</summary>

**0b11000101 (197)**. Upper four bits copied (mask 0), lower four flipped: 1010 → 0101.

</details>

**Q2.** Which C statement toggles PD2 and nothing else?

<details><summary>Show answer</summary>

**PORTD_OUT ^= 0b00000100;**. Bit 2 mask = 4. XOR flips it; the other bits XOR with 0 stay the same.

</details>

**Q3.** A device uses 5.1 kΩ and a charger uses 10 kΩ pull-ups to 5 V (a 3 A charger). What does the CC line read?

<details><summary>Show answer</summary>

**1.69 V**. 5 × 5.1/(10 + 5.1) = 1.689 V. A different Rp gives a different voltage; that’s how the charger advertises current.

</details>

**Q4.** CC1 = 5.0 V and CC2 = 0.95 V. What should connect() return?

<details><summary>Show answer</summary>

**2**. CC1 is outside 0.7–1.31 V, CC2 is inside → device on CC2.

</details>

**Q5.** CC1 = 0.21 V, CC2 = 5.0 V. Is a device connected?

<details><summary>Show answer</summary>

**No (return 0)**. 0.21 V is an active cable’s 1 kΩ Ra; 5 V is an open line. Neither is in the window.

</details>

**Q6.** The ALR square wave has a +Width of 520 ms and the power is 4.20 W. Energy per loop?

<details><summary>Show answer</summary>

**2.18 J**. 4.20 × 0.520 = 2.184 J.

</details>

**Q7.** A phone charges at an average 6.0 W for 75 minutes. What energy (kJ) does the project display?

<details><summary>Show answer</summary>

**27.0 kJ**. 6.0 × 4500 s = 27 000 J → shows 27.0 after dividing by 1000.

</details>

**Q8.** Why must the super capacitor’s long lead go in the square pad?

<details><summary>Show answer</summary>

**It’s polarised; square pad = +**. Like electrolytic caps, a supercap installed backwards is damaged (it can bulge or fail).

</details>


## Submission guide

- **Pre-lab:** measure_cc1 (2), measure_cc2 (2), do…while (5), AI response with code, instructions, assumptions (5).
- **Lab:** TA demo of detect/disconnect + energy; submit your commented code.
