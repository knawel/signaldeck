# Safety — notes for the design

Collected 2026-11-29 during the M2 build. What can go wrong with a 5 V USB headphone device, how
stage 1 and stage 2 differ, and what protection to add. The open items at the end are meant to be
picked up in M4 (stage 2 PCB) and M5 (volume / firmware).

## 1. Who or what is at risk

| Risk | Level | Why |
|---|---|---|
| Electric shock | none | 5 V is far below the extra-low-voltage limit (~50 V); every point can be touched |
| Hearing | **real** | the amp can play loud enough to damage hearing, and a firmware/USB glitch can hit full scale without warning |
| Headphones | stage 1: low; **stage 2: real** | DC or too much power heats the voice coil |
| Computer USB port | low | ports have their own overcurrent protection; a short just switches the port off |
| Heat / fire | low, but see chargers | a USB-C charger can deliver ≥ 3 A at 5 V into a short |

## 2. Numbers

- **Stage 1 maximum** (clean peak ≈ 0.61 V, ≈ 0.43 Vrms, M2 Q6): into 32 Ω,
  P = 0.43² / 32 ≈ 5.8 mW. At ~100 dB/mW (typical cheap 32 Ω headphone) that is ≈ **107 dB**.
  Harmless for the headphones, dangerous for ears within minutes.
- **Stage 2 maximum** (≈ 2 Vrms): into 32 Ω, P = 2² / 32 ≈ 125 mW → ≈ **121 dB**. Above the power
  rating of some headphones (often ~100 mW) and dangerous for ears very quickly.
- **Stage 2 DC fault** (output stuck near a rail, e.g. one LM27762 rail missing, a solder bridge, a
  damaged chip): 4.5 V into 32 Ω = 4.5² / 32 ≈ **0.63 W continuous**. Burns a voice coil in seconds
  to minutes.

## 3. Stage 1 (NJM4556A, M2): safe for headphones by design

- **C_out blocks DC.** Even if the op-amp failed with its output stuck at 0 V or 5 V, only a short
  pulse passes while C_out charges, never steady DC. Measured in A2: 0.3 mV across R_bleed.
- **Mute relay (Part B)** disconnects the headphones at power-up/down: no thump.
- **Low maximum power** (~6 mW): loud, but not enough to damage headphones.

Rule: no circuit change may ever bypass C_out.

## 4. Stage 2 (OPA1622 + LM27762, M4): needs protection added

DC-coupled from ±4.5 V, no output capacitor, no relay in the current plan (TIDA-01341 style). Good
for sound, but a fault goes straight into the headphones, and the output power is ~20× higher.

## 5. Open items for the design

| # | Protection | What it does | Where |
|---|---|---|---|
| 1 | **DC detector + output relay** (recommended) | RP2040 reads each output through an RC low-pass on an ADC pin. DC above ~50–100 mV for longer than ~0.3 s → relay off, OPA1622 EN off, LM27762 off. The relay disconnects the headphones physically, so it works even if the chip itself has failed. Needs a level shift: the output is bipolar, the ADC reads 0–3.3 V only. Same relay + transistor circuit as stage 1 | M4 schematic (add as a guided question) + firmware |
| 2 | **Firmware volume cap** (recommended) | start at a low volume after power-up; a maximum the host volume can't exceed; covers glitches (firmware bug, USB noise at full scale) | M5 firmware |
| 3 | Mute at power-up/down and on plug/unplug | OPA1622 EN + LM27762 PGOOD sequencing; mute when the headphone-detect switch changes | M4 + firmware |
| 4 | PTC resettable fuse, ~500 mA, in the 5 V line | limits damage from a short on the board; resets itself | M4 / final board |
| 5 | ESD protection at the jacks | small low-capacitance TVS diodes near the jacks, against static sparks from fingers | M4 / front-panel wiring |

## 6. Rules while developing

- Headphones only with `OUTPUT_SHIFT ≥ 4` (−24 dB); full scale only into dummy loads (M2 safety
  rules, `hardware/amp-stage1/README.md`).
- Never wear the headphones while flashing firmware, plugging in, or testing something new.
- Power from the **computer's USB port**, not a USB-C charger or power bank: a computer port limits
  the current into a short, a charger may deliver several amps.
- Don't leave the breadboard powered and unattended.
- Electrolytic polarity: check twice (reversed on the 5 V rail, they can vent).
- Plug USB in first, then connect the amp supply (inrush into 470 µF + 1000 µF), until Part B's
  soft-start switch exists.
