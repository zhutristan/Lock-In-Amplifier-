# Lock-In Amplifier

A discrete, op-amp-based lock-in amplifier designed to recover a weak modulated infrared optical signal from background noise using phase-sensitive detection; tailored for 1 kHz. 

**Authors:** Tristan Zhu

---

## Overview

A lock-in amplifier extracts a signal of known frequency from a noisy background by multiplying the incoming signal against a reference waveform of matched phase at that same frequency and then low-pass filtering the product. Components of the input that are not correlated with the reference — DC offsets, ambient light, 60 Hz noise (and overtones), broadband noise — average toward zero after the multiply-and-filter operation, while the component at the reference frequency collapses to a steady DC output proportional to the signal's amplitude.

This project implements that technique entirely in analog hardware on a breadboard to detect a 1 kHz square/sine-modulated infrared source (e.g., an IR LED or laser driven by a function generator) using a BPV111 phototransistor front end. The reference frequency and phase are supplied externally and adjusted in hardware so the multiplier (mixer) stays in phase with the incoming optical signal.

## Signal Chain

The circuit is built from five stages, matching the schematic in this repository (`Lock-In Amplifier Schematic.kicad_sch`):

1. **Optical Receiver (transimpedance amplifier)**
   A BPV11 IR phototransistor is reverse-biased and its photocurrent is converted to a voltage by an LF411CN op-amp configured as a transimpedance amplifier with a 20 kΩ feedback resistor (abs. gain of 20kV/A). This is the first point of amplification and the dominant source of input-referred noise in the system.

2. **High-Pass Filters (400 Hz corner)**
   Two-pole RC high-pass stages (9.8 nF / 43 kΩ each) follow the receiver to reject DC and 60 and 120 Hz noise before the signal reaches the mixer. A unity-gain follower buffers the filters from the next stage.

3. **Non-Inverting Amplifier**
   An LF411CN non-inverting stage (33 kΩ / 1 kΩ feedback network, gain ≈ 34) boosts the filtered signal to a usable level ahead of the multiplier.

4. **Reference / Phase-Splitter Path**
   A function generator supplies the 1 kHz, 4 Vpp reference used to drive the IR source and double as the lock-in reference. A phase-splitter stage (100 kΩ trim potentiometer, 9 nF capacitor, matched 9.8 kΩ resistors feeding an LF411CN configured as a difference amplifier) allows the reference phase to be adjusted so it is aligned with the optical signal arriving at the mixer. Phase alignment is critical — a phase-sensitive detector's output amplitude scales with the cosine of the phase error between signal and reference. This adjustment is done by hand.

5. **Mixer, Output Buffer, and Low-Pass Filter**
   An AD633 analog multiplier forms the phase-sensitive detector, multiplying the amplified signal by the phase-adjusted reference. The product is buffered by an LF411CN follower and passed through a single-pole low-pass filter (383 kΩ / 0.49 µF, ≈1 Hz corner) to reject everything except the DC component proportional to the correlated 1 kHz signal. The filtered output is brought out to a test point (TP1).

## Measured Performance

https://github.com/user-attachments/assets/ca8c2626-ed7d-4ccf-a1a8-205bc46dd689

_Preliminary test at night with a weak laser (~0.03mW); lock-in could capture a SNR>1 at a range of at least 13 meters (space wasn't big enough to test full range). In the video, this is shown by the 20mV DC offset on the oscilloscope (SNR=1 at ~13mV) as my partner holds the laser 13 meters away from the lock-in._

| Parameter | Value |
|---|---|
| System gain | 3 × 10⁴ V/A |
| Output filter corner | 1 Hz |
| Noise-equivalent bandwidth (NEBW) | 1.57 Hz |
| Output noise, RMS (no input) | 5.2 mV |
| Output noise, scaled to 1 Hz bandwidth | 0.55 mV/√Hz |
| Detection range | ≥ 18 m |
| Input sensitivity | 18 nA |

For a test in broad daylight, a 0.3mW infrared laser could be detected (had a SNR > 1) through all optical noise at least ~18 meters away (testing space wasn't big enough to see max distance).
## Repository Contents

- `Lock-In Amplifier Schematic.kicad_sch` — full circuit schematic (KiCad)
- `Lock-In Amplifier Photo.heic` — photo of the completed breadboard build

## Build Notes / Known Issues

The build is entirely breadboard-based, with twisted-pair wiring and minimized wire lengths to limit ground loops and pickup. During testing, the main practical obstacles were:

- **Ambient sunlight** overwhelming or adding significant noise to the phototransistor front end.
- **First-stage op-amp railing**, requiring care in setting DC bias and gain so the transimpedance stage doesn't saturate under strong ambient light.
- **Lens/optical alignment**, since the phototransistor's field of view is narrow enough that small misalignments with the IR source significantly reduce signal.
- **Parasitic Inductance and Capacitance** from long wires on the breadboard. 

## Adapting the Design for Other Target Frequencies

The 1 kHz corner of the two high-pass filters and the 1 kHz reference are specific to detecting a 1 kHz-modulated IR source — they are not a fixed feature of the lock-in architecture itself. The design can be retargeted to a different signal frequency with two changes:

1. **Replace the two 400 Hz high-pass filters with two notch (band-reject) filters**, tuned to 60 Hz and 120 Hz which is the more appropriate front-end filtering strategy when the signal of interest is near or below typical ambient noise frequency.
2. **Retune the reference oscillator** driving the phase-splitter stage to the new reference frequency, and re-adjust the phase-splitter trim pot to restore phase alignment between the reference and the incoming signal at the mixer.

With those two changes, the same transimpedance front end, gain stage, AD633 mixer, and output low-pass filter can be reused to lock in on a different modulation frequency.

## Future Improvements

- Characterizing and improving the photodetector stage itself.
- Adding grounded aluminum foil shielding around the circuit to further reduce pickup.
- Replacing the high-pass filters with true band-pass filters, removing the current limitation to high-frequency-only operation.

## Acknowledgments

My glorious partner Leopold Hainlein and our lab supervisor L Dana and Kutay Atkin 
