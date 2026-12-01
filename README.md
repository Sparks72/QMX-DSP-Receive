# QMX DSP Receive

Receive-audio DSP in the browser for the **QRP Labs QMX** (and any rig with audio out). It takes the radio's USB audio, or its I/Q stream, and cleans it up before it reaches your speakers. It has CW regeneration for weak signals, and SSB and AM filters with noise reduction.

**▶ Launch it:** https://sparks72.github.io/QMX-DSP-Receive/

Or download `index.html` and open it in Chrome or Edge. It is a single file with nothing to install.

---

## What it does

**CW**
- **Regeneration:** detects the keying of a weak CW signal and plays a clean tone in its place. You choose the output pitch and how much of the original audio is blended back in.
- **Weak-signal detector:** on synthetic test signals, copy stays above 80% down to about −8 dB SNR (2.5 kHz bandwidth) at 12–28 wpm. The earlier Classic detector is kept for comparison.
- **Click rejection** for switch-mode supplies, electric fences and static. A live **Detector** trace shows the signal, the decision threshold, the keying and the rejected clicks, with SNR and estimated speed.
- **Find pitch / Track** locks onto the signal.

**SSB and AM**
- Selectable **bandwidth** from 1.5 to 5 kHz, plus a **low cut**.
- **Noise reduction** (spectral subtraction) and an **auto-notch** for carriers and tuner-uppers.
- **Equaliser** presets (Speech clarity, Warm, DX punch) and **AGC**.
- **Synchronous AM** (both sidebands, upper or lower only) in I/Q mode.

**I/Q mode and spectrum**
- Works on the QMX's I/Q output, or on any SDR that outputs stereo I/Q, with a **noise blanker** on the raw ±24 kHz signal and **auto I/Q balance**.
- Spectrum display from ±3 to ±24 kHz. **Click a signal to tune to it.**

**CAT (optional)**
- Follows the radio's mode and frequency, shows the S-meter, and switches the QMX into I/Q mode and back (`Q91;` / `Q90;`, never stored).
- A QMX or QDX connects by USB with no speed to set. A rig on a serial cable (FTDI, CH340, CP210x or Prolific adapter) shows a **Speed** box after connecting.
- A banner warns you if the radio starts transmitting, for example because of a Virtual U3S schedule, and offers **Force receive**.

## Requirements

- **Chrome or Edge on a desktop computer.** CAT control uses Web Serial, which Firefox and Safari do not support. Audio processing alone works without CAT.
- The QMX's USB audio as the input device. The tool turns off the browser's echo cancellation and noise suppression on it.

## Author

Paul Harrison, G4ADF / DJ0CU

---

## ☕ Support

If this tool has been useful to you, you're welcome to buy me a coffee: **[paypal.me/PaulHarrison810](https://paypal.me/PaulHarrison810)**

More of my free browser tools: **[sparks72.github.io](https://sparks72.github.io/)**
