# Build Log

Use this file as a concise engineering notebook. Record what was actually built and measured, including failures.

---

## Milestone 0 - Project definition

**Status:** Done

### Current architecture

- RP2040-Zero USB controller
- PCM5102A DAC module
- analog stereo volume
- separate headphone amplifier (TBD)
- 3.5 mm + 6.35 mm outputs
- two analog L/R meters
- single USB-C cable for power and audio

### Next objective

Establish the smallest possible working digital audio chain:

```text
Computer -> USB-C -> RP2040-Zero -> I2S -> PCM5102A -> line output
```

### Success criteria

- host recognizes RP2040 as an audio playback device
- stable stereo playback
- correct left/right channels
- no obvious dropouts or digital artifacts
- PCM5102A produces clean line-level output

---

## Milestone 1 - USB audio to PCM5102A

**Status:** Working (playback); some tests still open  
**Date:** 2026-11-15  
**Hardware revision:** P1 (breadboard)  
**Firmware:** 0.1.0, tag `fw/v0.1.0` (`firmware/rp2040`, promoted from lab 8 Part C in 65770cd)

### Wiring

GP0 → BCK, GP1 → LCK, GP2 → DIN, 5V → VIN on its own jumper, GND; SCK → GND (no MCLK);
FLT, DEMP, FMT → GND, XSMT → 3V3. Details in [`pinout.md`](pinout.md).

### Firmware configuration

- UAC2, 48 kHz, 24-bit stereo (3-byte subslots), max packet 294 bytes (49 frames)
- asynchronous isochronous OUT endpoint + feedback endpoint (10.14 on the wire, for macOS)
- TinyUSB FIFO 16 packets (784 frames), playback starts at half full (392)
- feedback = own measured rate (48.00307 samples/frame) + P controller on the averaged FIFO level, KP 8
- I2S by PIO at 6.144 MHz, DMA ping-pong of 2 × 2 ms buffers
- output attenuated −24 dB in software (`OUTPUT_SHIFT 4`)
- Pico SDK 2.3.1 / TinyUSB 0.18; status over USB serial

### Host

- OS: macOS (version TBD)
- sample format: 24-bit / 48 kHz; Audio MIDI Setup shows "2 ch 24-bit Integer 48.0 kHz"

### Tests

- [x] USB enumeration ("signaldeck USB DAC")
- [x] continuous playback (YouTube, minutes, 0 short / 0 overflow with the controller)
- [ ] left channel correct
- [ ] right channel correct
- [ ] silence when no stream is active
- [ ] DAC output measured
- [x] listening test through powered speakers
- [x] pause / resume and switching outputs on the host (after the TinyUSB workaround)

### Measurements

Rough readings from the status line:

- fixed feedback 48.00000: the FIFO drains ~14 frames/s, so the board plays ~300 ppm fast against the Mac's clock
  (PIO divider alone accounts for +64 ppm; the rest is crystal mismatch)
- fixed feedback 48.00307 (own computed rate): still drains, more slowly
- P controller, KP 8: FIFO settles ~295 frames (~97 below target), feedback ≈ 48.0145
- KP 2000: settles near target but the feedback jitters strongly; KP 8 kept

### Problems / observations

- TinyUSB 0.18 on the RP2040 panicked ("ep 01 was already available") whenever the host
  restarted the stream after a pause. Worked around in `tud_audio_set_itf_close_EP_cb()`.
- picotool's `-f` ignores devices with a non-Raspberry-Pi vendor ID: flash with
  `--vid 0xcafe --pid 0x4008`.
- A refill after running dry is only ~8–10 ms of silence: hard to hear in music, obvious on a sine tone.
- Starving the main loop (`sleep_ms(5)`) loses USB packets and makes the DMA replay stale buffers.

### Changes for next revision

- firmware volume (encoder + UAC2 Feature Unit), then retire the fixed −24 dB attenuation
- optional: PI controller (removes the steady FIFO offset), 44.1 kHz, Windows feedback format

---

## Milestone 2 - Headphone amplifier stage 1 (NJM4556A) + power sequencing

Work folder: `hardware/amp-stage1/`

**Status:** In progress (Part A: A1–A3 done for the left channel; right channel next, on a second breadboard). Part A: amplifier on the breadboard. Part B: soft-start rail, mute relay,
`amp_on()`/`amp_off()` sequencing, measured power budget.

### A1 — supply section (2026-11-28)

Built on a 5 × 7 cm perfboard that plugs into the breadboard's shared 5 V / GND rails: FB1 in the
+5 V line, C_bulk 470 µF, VREF divider, C_ref 47 µF. No op-amp yet. U1 (NJM4556AM) is soldered on
its PA0001C SOIC-8 → DIP-8 adapter, with header pins for the breadboard.

- FB1 (Fastron 06H-102X-00) turned out to be a **4-lead** part: two windings of 1.5 turns on one core
- Divider resistors measured: R_top 9.84 kΩ, R_bot 9.92 kΩ (1 % parts), ratio 0.502
- Unpowered checks: V+ ↔ GND climbs to ≈ 19.8 kΩ as the capacitors charge (no short); polarity checked

Measured, USB plugged in first, then the amp supply connected:

| Point | Reading |
|---|---|
| V+ → GND | 5.11 V |
| V+ → VREF | 2.586 V |
| VREF → GND | 2.609 V |
| RP2040-Zero 3V3 → GND | 3.328 V |

VREF / (V+ − VREF) = 2.609 / 2.586 = 1.009, which matches R_bot / R_top = 1.008. The two halves add
up to 5.195 V, not 5.11 V: VBUS moves by tens of mV as the load changes, and the readings were taken
at different moments. Nothing warm.

### A2 — chip in, no load, no signal (2026-11-29)

U1 on the breadboard across the centre gap, 100 nF + 10 µF soldered on the adapter's pin 8 / pin 4
pads. Channel A (left) fully built (C_in, R_b 100 kΩ, R_s 4.7 Ω, C_out 1000 µF, R_bleed 560 Ω,
relay bridged, C_in input left open). Channel B parked: pin 7 → pin 6, pin 5 → VREF via R_b 100 kΩ.

**Fault found:** the pin 4 row (ground point) had no jumper to the GND rail. Symptom: 0.69 V between
pins 8 and 4 (one diode drop: the chip got its ground through its protection diodes). Fixed with one
jumper from the pin 4 row to the GND rail. No damage seen.

| Measurement | Reading | Expected |
|---|---|---|
| Supply current, whole amp (meter in series in 5 V) | ~9 mA at switch-on, settles at **8.21 mA**, chip cool | ≈ 9 mA typ / 12 mA max (Q7, at ±15 V) + 0.26 mA VREF divider |
| Pin 8 → pin 4 | 5.22 V | ~5.1 V |
| VREF | 2.611 V | ≈ V+/2 |
| Pin 3 (+IN A) | 2.593 V | ≈ VREF (the meter's 10 MΩ loads the 100 kΩ R_b: ≈ −26 mV) |
| Pin 1 (OUT A) | 2.618 V | ≈ VREF |
| Pin 7 (OUT B) | 2.619 V | ≈ VREF |
| L OUT (across R_bleed) | 0.3 mV | ~0 mV |

Both followers work; the outputs sit 7–8 mV above VREF (input offset + bias current × 100 kΩ).
Idle current: 8.21 − 0.26 (divider) ≈ 7.95 mA for the chip, just under the 9 mA typical: no sign of
oscillation. (A first reading of 2.33 mA was a measuring mistake, corrected the same day.)

### A3 — 33 Ω dummy load, no signal (2026-11-29)

33 Ω from L OUT to the pin 4 row (ground point). Channel B still parked.

| Measurement | Reading | Expected |
|---|---|---|
| Supply current | 8.2 mA, chip cool | unchanged from A2 |
| DC across 33 Ω | → 0 mV after a few seconds | a few mV at most |
| Pin 1 → GND | 2.545 V | ≈ VREF (VBUS was lower than in A2) |
| Pin 1 → VREF | 5.6 mV | within ~10 mV |

Passed. Pin 1 alone moved 73 mV from A2 because VBUS (and VREF with it) was lower; measured
against VREF the offset is unchanged.

Planned tests (multimeter, dummy loads 33 Ω / 82 Ω, then headphones):

- [ ] idle supply current near the datasheet value, chip cool (no oscillation)
- [ ] DC offset across the load
- [ ] output level vs digital level at 1 kHz (or 400 Hz): where clipping starts
- [ ] no hum/hiss audible at maximum with nothing playing
- [ ] no thump at power-up/down and USB plug/unplug
- [ ] 3.5 mm and 6.35 mm outputs
- [ ] 16 Ω accidental load: reduced output, no damage
- [ ] measured power budget → USB `bMaxPower`

---

## Milestone 3 - Enclosure mockup (3D printed)

Work folder: `mechanical/enclosure/v0/` (OpenSCAD model, export script, README with mounting plan)

**Status:** Not started

Goal: a basic printed enclosure to try the placement of boards, knob, sockets, toggle and meters
before the amp PCB fixes its outline. Detailed concept in `enclosure.md`.

Planned work:

- measure the real parts: jacks, encoder + knob, toggle, RP2040-Zero, DAC module, stage 1 amp
- meters as dummy blocks until a model is chosen
- place both front subpanels, the USB-C on the rear, the internal boards and wiring paths
- derive the amp PCB outline, mounting holes and connector position for M4
- record the dimensions that change the PCB or the final enclosure

---

## Milestone 4 - Amplifier stage 2 PCB (OPA1622 + LM27762), hw P2

Work folder: `hardware/amp-stage2/` (guide in its README; KiCad project in `kicad/`)

**Status:** Phase 1 (reading + questions) started 2026-11-19, in parallel with M2. Phases 1–3
(reading, KiCad setup, schematic) need no parts; layout waits for the M3 tray outline.

Design and order a small amp board based on TI TIDA-01341, built to be debugged and adjusted:

- current-measurement jumpers on each rail; a jumper separating supply and amplifier
- LM27762 output voltage set by resistor footprints (±4.0/4.5/5 V); gain set by footprints (1 to ~3)
- optional footprints: input capacitors, output series resistor, feedback capacitor, ferrite (0 Ω bypass)
- test points on rails, power-good, enables, inputs, outputs and ground (with scope ground spots)
- enable/shutdown pins on a header with default pulls; footprint for a level shifter if needed
- the 8-pin amp-module connector from `pinout.md`; mounting holes from M3; revision on silkscreen
- before ordering: OPA1622 enable-pin logic check, schematic review, assembly-service stock check

Planned tests: the M2 test list again, plus rails within tolerance, and power-good and shutdown behavior.

---

## Milestone 5 - Volume + analog meters

Work folder: `firmware/rp2040/` (meter driver hardware: `hardware/`)

**Status:** Not started

Planned tests:

- [ ] encoder: 1 dB steps, no missed or reversed steps
- [ ] OS volume slider works (UAC2 Feature Unit), independent of the knob
- [ ] no clicks when the volume changes
- [ ] meter levels independent of the knob, LEFT/RIGHT independence
- [ ] useful attack and decay behavior
- [ ] calibration repeatability
- [ ] meter illumination power/noise

---

## Milestone 6 - Final mechanical design

**Status:** Not started

Planned work:

- verify real component clearances
- define enclosure dimensions
- position two front subpanels
- confirm meter size
- design metal panels
- test red leather treatment/accent
