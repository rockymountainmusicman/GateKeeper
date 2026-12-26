# GateKeeper

Gate, expander and ducker with a live display. An Umberfield plugin, built as a VST3 and a standalone app with JUCE 8.
This is an independent design. It is not affiliated with or endorsed by any other plugin maker.

![GateKeeper](docs/GateKeeper.png)

## Build

```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
ctest --test-dir build -C Release --output-on-failure
```

The VST3 and the standalone app end up in `build/GateKeeper_artefacts/Release`. On every push, GitHub Actions builds Windows,
macOS and Linux, runs the DSP test and makes the Windows installer (`GateKeeper-Setup.exe`, under the run's artifacts).

## Modes
* **Classic**: a hard gate. Attack and Release are straight ramps: the time to open fully and to close fully.
* **Smooth**: the same gate with soft (exponential) curves, for vocals, guitars and anything where a click would show.
* **Expander**: downward expansion with **Ratio** (1:1 to 1:20). 10 dB under the threshold at 1:3 is turned down by another 20 dB.
  **Range** sets the most it ever turns down.
* **Ducker**: the other way round. While the key is over the threshold, the signal is turned down by **Duck** (the Range knob).
  Use the external key for voice-over ducking or sidechain pumping.

## Controls
* **Threshold** (-80 to 0 dB): the gate opens when the key goes over it. You can also drag the white line in the display.
* **Hysteresis** (0 to 20 dB): once open, the gate only closes when the key falls this far under the threshold (the dashed line).
  It stops a note that hovers around the threshold from chattering.
* **Range** (0 dB to -inf): how far a closed gate turns the signal down. Less than -inf keeps some of the bleed for a natural sound.
* **Knee** (0 to 24 dB): softens the threshold.
* **Attack** (0.01 to 250 ms), **Hold** (0 to 500 ms), **Release** (5 ms to 4 s).
* **Lookahead** (0 to 10 ms): delays the audio so the gate is already open when a transient arrives. It adds that much latency,
  reported to the host.
* **Key**: *Internal* (the input opens the gate) or *External* (the sidechain input; switch it on in your host's routing).
  If the host sends no sidechain, the input is used and the line under LISTEN says so.
* **SC Gain**, **SC HPF**, **SC LPF**: shape the key only. The high-pass stops bass and bleed opening a snare gate, the low-pass stops
  cymbals opening a kick gate. **LISTEN** lets you hear the filtered key while you set them.
* **Link** (0 to 100 %): at 100 % both sides open together; at 0 % each side gates on its own.
* **Mix**: gated against dry, for parallel gating. **Output**: level.

The display shows the last four seconds: input (grey), output (green) and the gain reduction (red, from the top). The panel on
the right is the curve for the current settings; the faint line is the close point when hysteresis is set. The light next to the
name is green while the gate is open (amber while a Ducker is ducking).

## Presets
Eleven factory presets plus Default (Kick Tight, Snare Gate, Toms Natural, Vocal Cleanup, High-Gain Guitar Noise, Overheads Expand, Bass
Expander, Gated Reverb, Voice-Over Duck, Sidechain Pump, Kick Trigger) and your own: **Save** writes
`Documents / Umberfield Presets / GateKeeper / <name>.ufxpreset`. Presets marked *(key)* expect the external sidechain.

## Notes
* Mono and stereo. The sidechain input is optional and off by default, so hosts that do not route sidechains (and The Modular DAW)
  load it as a plain stereo insert.
* The DSP is in `Source/dsp/GateDsp.h`, with no JUCE in it; `tests/DspTest.cpp` checks the curve, hysteresis, hold, lookahead,
  expander, ducker, stereo link, sidechain filters, mix and listen.

## Installing (Windows, Mac and Linux)

Every push builds all three on GitHub. Open the run under **Actions** and download from its artifacts:

- **GateKeeper-Windows** (from *Build*): run `GateKeeper-Setup.exe`. The VST3 goes to `C:\Program Files\Common Files\VST3\Umberfield Audio`, the app to
  `C:\Program Files\Umberfield Audio`, with a Desktop shortcut if you want one.
  A copy from before the Umberfield Audio folder is removed. The bare VST3 is in the download too.
- **GateKeeper-Mac** (from *Build Mac*): open `GateKeeper-Mac.pkg`, for Intel and Apple Silicon, macOS 11 or later. It installs the VST3, the Audio
  Unit (Logic, GarageBand), and the app in *Applications / Umberfield Audio* with a Desktop shortcut if you want one. It is not signed with an Apple developer account, so the first time macOS
  blocks it: open *System Settings > Privacy & Security* and click *Open Anyway*.
- **GateKeeper-Linux** (from *Build*): unpack `GateKeeper-Linux.tar.gz` and run `./install.sh`. The VST3 goes to `~/.vst3/Umberfield Audio`, the app to
  the applications menu, with a Desktop shortcut if you want one.
  `./install.sh --uninstall` removes it. Built on Ubuntu 24.04 (needs glibc 2.39 or later).

## Bookends

The strip along the bottom puts the two amplifiers of Umberto's hand-built pedal around the whole plugin: a MOSFET booster with a
fixed 5k resistor in front and a Fetzer Valve JFET stage behind, with a volume knob ahead of the JFET. It is off by default and then a plain wire, so songs
saved before it sound the same. **Volume** at 0 dB is as loud as without Bookends; higher is louder and warmer. Switched on, the
two stages add about one sample of delay (0.02 ms), which is not reported to the host. Factory presets leave the strip as it is.
