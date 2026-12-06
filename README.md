<img src="./graphics/icon.png" height="160">

# Modulate Schema

[![License](https://img.shields.io/badge/license-Apache%202-4EB1BA.svg)](https://www.apache.org/licenses/LICENSE-2.0.html)
[![Latest Release](https://img.shields.io/github/v/release/pranavpandey/modulate-schema?color=e75889&label=schema)](https://github.com/pranavpandey/modulate-schema/releases)
[![Download](https://img.shields.io/badge/modulate-v1.1.0-e75889?style=flat&logo=gumroad&logoColor=82e1ca)](https://modulate.pranavpandey.com)

The **Modulate Schema** is an open, declarative JSON specification for defining real-time DSP audio algorithms, dynamic control parameters, dynamic bindings, multi-track groovebox sequence patterns, and adaptive UI themes. It powers the Modulate Audio Engine, allowing creators and developers to build, distribute, and monetize customizable preset files (`.json`) or bundled preset packs (`.json` / `.modpack` / `.zip`) without writing C++ or compiling native binaries.

---

## Preset Schema

The blueprint below outlines all supported keys, data types, allowed enumerations, and execution scopes required for building fully compliant Modulate presets.

```json
{
  "version": "1.1.0",
  "metadata": {
    "name": "string",
    "author": "string",
    "category": "string",
    "pack_id": "string",
    "description": "string"
  },
  "groovebox": { "...": "see Groovebox Block below" },
  "master_fx": { "...": "see Master FX Block below" },
  "dsp": { "...": "see DSP Block below" },
  "controls": ["see Controls Block below"],
  "macros": ["see Macros Block below"],
  "bindings": ["see Bindings Block below"],
  "ui": { "...": "see UI Block below" }
}

```

> Please check [/presets](./presets) directory for real-world showcase.

---

## Schema Properties Breakdown

### Metadata Block (`metadata`)

Defines public catalog information for preset selection and pack management.

| Property | Type | Required | Description |
| :------- | :--: | :-------:| :---------- |
| `name` | String | Yes | Display name of the preset shown in the UI. |
| `author` | String | Yes | Creator or vendor name. |
| `category` | String | Yes | Sub-category grouping (e.g., Modulation, Transformation, Distortion, Groovebox / Sequence). |
| `pack_id` | String | Yes | Target pack identifier (`factory`, `essentials`, or custom pack ID). |
| `description` | String | No | Short explanation of the DSP algorithm and acoustic output. |

---

#### Groovebox Block (`groovebox`)

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `enabled` | Boolean | `false` | - | Enables the internal sequence engine. |
| `bpm` | Float | `120.0` | `40.0` .. `240.0` | Sequencer tempo in BPM. |
| `swing` | Float | `0.0` | `0.0` .. `0.75` | Global shuffle swing amount. |
| `playback_mode` | String | `"chain"` | `pattern` / `chain` | Arrangement playback mode. |
| `current_pattern` | String | `"pat_verse"` | - | Default active pattern key. |
| `song_chain` | Array | `[]` | Max 64 | Pattern key arrangement sequence. |
| `arp` | Object | `{}` | - | Global Arpeggiator configuration (`enabled`, `mode`, `rate`, `octaves` `1..4`, `gate` `0.1..1.0`, `latch`). |
| `scale` | Object | `{}` | - | Global scale quantization (`enabled`, `root_note`, `scale_type`). |
| `synths` | Map | `{}` | Max 8 | Synthesis voice configurations. |
| `patterns` | Map | `{}` | Max 32 | Multi-track sequence patterns. |

#### Synth Voice Configuration (`synths.<voice_key>`)

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `name` | String | Voice Key | - | Display label for voice. |
| `sample_formula` | String | `"0.0"` | - | Expression executed per audio frame. |
| `block_formula` | String | `""` | - | Expression executed per buffer block. |
| `polyphony` | Integer | `1` | `1` .. `16` | Voice polyphony count. |
| `attack` | Float | `0.004` | `0.001` .. `5.0`s | Envelope attack time. |
| `decay` | Float | `0.22` | `0.001` .. `5.0`s | Envelope decay time. |
| `sustain` | Float | `0.6` | `0.0` .. `1.0` | Envelope sustain level. |
| `release` | Float | `0.25` | `0.001` .. `8.0`s | Envelope release time. |
| `env_curve` | String | `"exponential"` | `exponential` / `linear` / `logarithmic` | Envelope response curve. |
| `unison_voices` | Integer | `1` | `1` .. `8` | Stacked unison voice count. |
| `unison_detune` | Float | `12.0` | `0.0` .. `100.0` | Unison pitch detuning in cents. |
| `arp` | Object | `{}` | - | Voice-level Arpeggiator settings (`enabled`, `mode`, `rate`, `octaves` `1..4`, `gate` `0.1..1.0`, `latch`). |
| `sample_slot` | Object | `{}` | - | Granular/PCM sample slot settings. |

#### Pattern Settings (`patterns.<pattern_key>`)

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `name` | String | `""` | - | Optional pattern display name. |
| `length_steps` | Integer | `16` | `1` .. `128` | Default pattern step length. |
| `time_sig_numerator` | Integer | `4` | `1` .. `32` | Time signature numerator. |
| `time_sig_denominator` | Integer | `4` | `1` .. `32` | Time signature denominator. |
| `is_fill_pattern` | Boolean | `false` | - | Marks pattern as a fill variation. |
| `alt_pattern_key` | String | `""` | - | Alternate pattern key reference. |
| `tracks` | Map | `{}` | Max 8 | Track configurations keyed by `track_key`. |

#### Track Settings (`patterns.<pattern_key>.tracks.<track_key>`)

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `name` | String | Track Key | - | Display label for track. |
| `mute` | Boolean | `false` | - | Track mute state. |
| `solo` | Boolean | `false` | - | Track solo state. |
| `volume` | Float | `1.0` | `0.0` .. `2.0` | Track gain. |
| `pan` | Float | `0.0` | `-1.0` .. `1.0` | Stereo panning. |
| `fx_send` | Float | `1.0` | `0.0` .. `1.0` | Master FX bus send level. |
| `delay_send` | Float | `0.0` | `0.0` .. `1.0` | Delay effect send level. |
| `reverb_send` | Float | `0.0` | `0.0` .. `1.0` | Reverb effect send level. |
| `filter_cutoff` | Float | `20000.0` | `20.0` .. `20000.0` | Filter cutoff frequency in Hz. |
| `filter_type` | String | `"off"` | `off` / `lowpass` / `highpass` / `bandpass` / `notch` | Track filter mode. |
| `track_length_steps` | Integer | `16` | `1` .. `128` | Individual track step length (polyrhythm). |
| `clock_divider` | Float | `1.0` | `0.125` .. `4.0` | Speed rate multiplier. |
| `swing_offset` | Float | `0.0` | `-0.25` .. `0.25` | Per-track swing offset. |
| `playback_direction` | String | `"forward"` | `forward` / `reverse` / `ping_pong` / `random` | Sequence playback movement direction. |
| `sidechain_source_track` | String | `""` | - | Source synth or track key for dynamic sidechain compression. |
| `arp` | Object | `{}` | - | Track-level Arpeggiator settings (`enabled`, `mode`, `rate`, `octaves` `1..4`, `gate` `0.1..1.0`, `latch`). |
| `euclidean` | Object | `{}` | - | Algorithmic Euclidean pattern generator (`enabled`, `pulses` `0..128`, `steps` `1..128`, `rotation` `-64..64`). |
| `scale` | Object | `{}` | - | Track-level scale quantization (`enabled`, `root_note`, `scale_type`). |

#### Sequence Step Parameters (`patterns.<pattern_key>.tracks.<track_key>.steps[i]`)

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `step` | Integer | `0` | `0` .. `track_length_steps - 1` | Step index on grid. |
| `active` | Boolean | `false` | - | Trigger state. |
| `note` | String | `"C4"` | - | Primary note label. |
| `notes` | Array | `["C4"]` | - | Array of note labels for polyphonic chord steps. |
| `gate` | Float | `0.85` | `0.01` .. `1.0` | Gate length fraction. |
| `velocity` | Float | `1.0` | `0.0` .. `1.0` | Step velocity. |
| `pitch_bend` | Float | `0.0` | `-1.0` .. `1.0` | Pitch bend offset. |
| `ratchet` | Integer | `1` | `1` .. `8` | Sub-step re-triggers per step interval. |
| `probability` | Float | `1.0` | `0.0` .. `1.0` | Trigger probability. |
| `micro_timing` | Float | `0.0` | `-0.5` .. `0.5` | Micro-timing offset. |
| `trig_condition` | String | `"always"` | `always` / `1:2` / `2:2` / `1:4` / `fill` / `not_fill` | Conditional trigger logic. |
| `lfo_phase_lock` | Float | `-1.0` | `-1.0` .. `1.0` | Per-step LFO phase reset/lock (`>= 0.0` serialized). |
| `lfo_speed_lock` | Float | `-1.0` | `-1.0` .. `100.0` | Per-step LFO rate lock (`>= 0.0` serialized). |
| `slice_index` | Integer | `-1` | `-1` .. `63` | Sliced sample marker index (`>= 0` serialized). |
| `locks` | Map | `{}` | `K1..K8` (`-100.0` .. `100.0`) | Parameter automation locks (e.g. `{"K1": 0.8}`). |

---

### Master FX Block (`master_fx`)

Top-level (`master_fx`) or nested (`groovebox.master_fx`) bus parameters for final output and send routing.

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `master_volume` | Float | `1.0` | `0.0` .. `2.0` | Master output volume. |
| `master_filter_cutoff` | Float | `20000.0` | `20.0` .. `20000.0` | Master lowpass filter cutoff frequency in Hz. |
| `delay_send_level` | Float | `0.0` | `0.0` .. `1.0` | Master delay send routing level. |
| `reverb_send_level` | Float | `0.0` | `0.0` .. `1.0` | Master reverb send routing level. |

### DSP Block (`dsp`)

Configures real-time mathematical processing evaluated by the embedded **ExprTk** expression engine.

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `sample_formula` | String | `"x"` | - | Per-sample processing signal formula. |
| `block_formula` | String | `""` | - | Pre-computation script run per buffer block. |
| `buffer_size` | Integer | `512` | `16` .. `4096` | Processing block frame count. |
| `oversampling` | Integer | `1` | `1` .. `16` | Oversampling factor. |

#### Standard Built-in DSP Environment Variables

The runtime engine automatically injects the following variables and functions into the processing environment:

| Variable / Function | Type / Args | Limits / Range / Clamps | Description |
| :------------------ | :---------: | :---------------------: | :---------- |
| `x` | Audio | $[-1.0, 1.0]$ | Current input sample value. |
| `in` / `input` | Audio | $[-1.0, 1.0]$ | Aliases for current input sample value. |
| `out` / `output` | Audio | $[-1.0, 1.0]$ | Evaluated output sample value. |
| `t` / `time` | Time | $\ge 0.0$ | Running elapsed time in seconds. |
| `dt` | Time | $> 0.0$ | Effective sample delta time in seconds ($1 / \text{effective sample rate}$). |
| `sr` / `sampleRate` / `sample_rate` | Sample Rate | $> 0.0$ | Effective sample rate in Hz (including oversampling). |
| `nyquist` | Frequency | $> 0.0$ | Nyquist frequency in Hz ($\text{sr} / 2$). |
| `inv_sr` | Rate | $> 0.0$ | Inverse effective sample rate ($1 / \text{sr}$). |
| `beat` | Transport | Unbounded | Musical beat position. |
| `bar` | Transport | Unbounded | Musical bar position. |
| `phase` | Transport | $[0.0, 1.0)$ | Beat phase position. |
| `time_sig_num` / `ts_num` | Transport | $\ge 1$ | Time signature numerator. |
| `time_sig_denom` / `ts_denom` | Transport | $\ge 1$ | Time signature denominator. |
| `t_step` | Time | $\ge 0.0$ | Step-relative running time for synth voices. |
| `K1` .. `K8` | Control | $[-100.0, 100.0]$ | Dynamic parameter values bound to UI controls. |
| `M1` .. `M8` | Macro | $[0.0, 1.0]$ | Performance macro scene values. |
| `note_freq` / `freq` | Pitch | $0.0 .. 20000.0$ | Pitch frequency in Hz. |
| `seq_note` / `note` | Pitch | $0.0 .. 127.0$ | MIDI note number. |
| `bpm` / `tempo` | Tempo | $40.0 .. 240.0$ | Sequencer tempo in BPM. |
| `swing` | Groove | $0.0 .. 0.75$ | Global shuffle swing amount. |
| `seq_step` / `step` | Sequence | $0 .. 127$ | Current sequence step index. |
| `seq_gate` / `gate` | Sequence | $0.01 .. 1.0$ | Active step gate length fraction. |
| `seq_vel` / `vel` / `velocity` | Sequence | $0.0 .. 1.0$ | Active step velocity. |
| `attack` | Envelope | $\ge 0.0001$s | Voice envelope attack time. |
| `decay` | Envelope | $\ge 0.0001$s | Voice envelope decay time. |
| `sustain` | Envelope | $0.0 .. 1.0$ | Voice envelope sustain level. |
| `release` | Envelope | $\ge 0.0001$s | Voice envelope release time. |
| `ch` / `channel` | Channel | $0 .. (\text{numCh} - 1)$ | Current channel index. |
| `numCh` / `num_ch` | Channel | $1 .. 8$ | Total active audio channel count. |
| `pan_pos` | Spatial | $[-1.0, 1.0]$ | Stereo/spatial pan position. |
| `azimuth` | Spatial | $-180.0^\circ .. 180.0^\circ$ | Spatial panning azimuth angle. |
| `elevation` | Spatial | $-90.0^\circ .. 90.0^\circ$ | Spatial elevation angle. |
| `divergence` | Spatial | $0.0 .. 1.0$ | Spatial sound field divergence. |
| `x1` / `prev_x`, `x2` | Feedback | Unbounded | Previous input samples ($n-1, n-2$). |
| `y1` / `prev_y`, `y2` | Feedback | Unbounded | Previous output samples ($n-1, n-2$). |
| `env` / `envelope` / `envelopeValue` | Modulator | $0.0 .. 1.0$ | Voice envelope generator state. |
| `mod_wheel` / `modWheelValue` | Modulator | $0.0 .. 1.0$ | Host MIDI modulation wheel value. |
| `pitch` / `pitch_bend` / `pitchBendValue` | Modulator | $-1.0 .. 1.0$ | Host MIDI pitch bend value. |
| `lfo_sine` / `lfoSine` | Modulator | $[-1.0, 1.0]$ | Engine LFO sine wave output. |
| `lfo_tri` / `lfoTri` | Modulator | $[-1.0, 1.0]$ | Engine LFO triangle wave output. |
| `lfo_saw` / `lfoSaw` | Modulator | $[-1.0, 1.0]$ | Engine LFO sawtooth wave output. |
| `lfo_sqr` / `lfoSqr` | Modulator | $\{-1.0, 1.0\}$ | Engine LFO square wave output. |
| `saw(phase)` | `1` arg | Phase in radians; output $[-1.0, 1.0]$ | Sawtooth wave generator ($0 \le \text{phase} < 2\pi$). |
| `tri(phase)` | `1` arg | Phase in radians; output $[-1.0, 1.0]$ | Triangle wave generator ($0 \le \text{phase} < 2\pi$). |
| `square(phase)` / `sqr_wave(phase)` | `1` arg | Phase in radians; output $\{-1.0, 1.0\}$ | Square wave generator ($0 \le \text{phase} < 2\pi$). |
| `pulse(phase, duty)` | `2` args | Phase in rads; $0.01 \le \text{duty} \le 0.99$; output $\{-1.0, 1.0\}$ | Pulse wave generator with variable duty cycle. |
| `noise()` | `0` args | Output $[-1.0, 1.0]$ | Uniform white noise generator. |
| `wrap(val, min, max)` | `3` args | Any `val`; $\text{min} < \text{max}$; output $[\text{min}, \text{max}]$ | Wraps value within specified `min` and `max` limits. |
| `lerp(a, b, t)` | `3` args | Clamped $0.0 \le t \le 1.0$; output $[a, b]$ | Linear interpolation between `a` and `b` by fraction `t`. |
| `db2gain(db)` | `1` arg | Clamped $-144.0 \le \text{dB} \le +36.0$; output $[0.0, 63.09]$ | Converts decibel value to linear amplitude gain. |
| `gain2db(gain)` | `1` arg | Floor at $1.0 \times 10^{-5}$; output $\ge -100.0\text{ dB}$ | Converts linear amplitude gain to decibels. |
| `drive(x, k)` | `2` args | Clamped $0.0 \le k \le 100.0$; output $(-1.0, 1.0)$ | Hyperbolic saturation drive $\tanh(x \cdot (1 + k))$. |
| `foldback(x, thresh)` | `2` args | Clamped $0.001 \le \text{thresh} \le 10.0$; output $[-\text{thresh}, \text{thresh}]$ | Wave-folding distortion above threshold limit. |
| `fx_delay(x, delay_sec, feedback)` | `3` args | `delay_sec` clamped $0.00005..1.4$s; `feedback` clamped $-0.95..0.95$ | Smoothed delay line with feedback and Hermite interpolation. |
| `fx_svf(x, freq_hz, q, mode)` | `4` args | `mode`: `0`=LP, `1`=HP, `2`=BP, `3`=Notch | State-variable filter per channel. |
| `fx_env(x, attack_ms, release_ms)` | `3` args | `attack_ms` ($0.1..2000$ms), `release_ms` ($0.5..5000$ms) | Per-channel envelope follower. |
| `fx_dc(x)` | `1` arg | Input `x` | Per-channel DC-blocking high-pass filter ($10\text{ Hz}$). |
| `fx_sh(trig, val)` | `2` args | Trigger signal `trig`, value `val` | Per-channel sample-and-hold triggered on rising signal. |
| `beats_to_sec(beats)` | `1` arg | `beats` count; BPM clamped $20.0..400.0$ | Converts beat count to seconds using current BPM. |
| `PI` / `pi` | Constant | $3.14159265...$ | Archimedes' constant $\pi$. |
| `TAU` / `tau` | Constant | $6.28318530...$ | Circle constant $2\pi$. |
| `HALF_PI` | Constant | $1.57079632...$ | Half of $\pi$ ($\pi / 2$). |
| `E` / `e` | Constant | $2.71828182...$ | Euler's number $e$. |
| `SQRT2` / `INV_SQRT2` | Constant | $1.41421356...$ / $0.70710678...$ | Square root of 2 and its reciprocal. |
| `CH_LEFT` .. `CH_BR` | Constant | $0.0 .. 7.0$ | Surround channel index constants (`CH_LEFT`=0, `CH_RIGHT`=1, `CH_CENTER`=2, `CH_LFE`=3, `CH_LS`=4, `CH_RS`=5, `CH_BL`=6, `CH_BR`=7). |

#### Built-in Waveform & DSP Functions

In addition to standard ExprTk mathematical functions (`sin`, `cos`, `tanh`, `exp`, `abs`, etc.), the compiler registers custom audio DSP functions:

| Function | Arguments | Input Limits / Parameter Clamps | Output Range | Description |
| :------- | :-------: | :-----------------------------: | :----------: | :---------- |
| `saw(phase)` | `1` | Phase in radians | $[-1.0, 1.0]$ | Sawtooth wave generator ($0 \le \text{phase} < 2\pi$). |
| `tri(phase)` | `1` | Phase in radians | $[-1.0, 1.0]$ | Triangle wave generator ($0 \le \text{phase} < 2\pi$). |
| `square(phase)` / `sqr_wave(phase)` | `1` | Phase in radians | $\{-1.0, 1.0\}$ | Square wave generator ($0 \le \text{phase} < 2\pi$). |
| `pulse(phase, duty)` | `2` | Phase in rads; $0.01 \le \text{duty} \le 0.99$ | $\{-1.0, 1.0\}$ | Pulse wave generator with variable duty cycle. |
| `noise()` | `0` | None | $[-1.0, 1.0]$ | Uniform white noise generator. |
| `wrap(val, min, max)` | `3` | Any `val`; $\text{min} < \text{max}$ | $[\text{min}, \text{max}]$ | Wraps value within specified `min` and `max` limits. |
| `lerp(a, b, t)` | `3` | Clamped $0.0 \le t \le 1.0$ | $[a, b]$ | Linear interpolation between `a` and `b` by fraction `t`. |
| `db2gain(db)` | `1` | Clamped $-144.0 \le \text{dB} \le +36.0$ | $[0.0, 63.09]$ | Converts decibel value to linear amplitude gain. |
| `gain2db(gain)` | `1` | Floor at $1.0 \times 10^{-5}$ | $\ge -100.0 \text{ dB}$ | Converts linear amplitude gain to decibels. |
| `drive(x, k)` | `2` | Clamped $0.0 \le k \le 100.0$ | $(-1.0, 1.0)$ | Hyperbolic saturation drive $\tanh(x \cdot (1 + k))$. |
| `foldback(x, thresh)` | `2` | Clamped $0.001 \le \text{thresh} \le 10.0$ | $[-\text{thresh}, \text{thresh}]$ | Wave-folding distortion above threshold limit. |

---

### Controls & Macro Morphing Blocks (`controls` / `macros`)

#### Dynamic Knobs / Sliders (`controls`)

Defines interface parameters bound to `K1..K8` inside DSP expressions.

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `id` | String | `"K1"` | `K1` .. `K8` | Parameter key referenced in formulas. |
| `label` | String | `"Param"` | - | Human-readable UI label. |
| `default` | Float | `0.0` | `-100.0` .. `100.0` | Default parameter value. |
| `min` | Float | `-100.0` | `-100.0` .. `100.0` | Minimum value bound. |
| `max` | Float | `100.0` | `min` .. `100.0` | Maximum value bound. |
| `step` | Float | `0.01` | `0.001` .. `10.0` | Stepping resolution. |
| `is_bipolar` | Boolean | `false` | - | Enables bipolar UI rendering (-100 to +100). |

#### Macro Morphing Scenes (`macros`)

Defines performance Macro knobs (`M1..M8`) scaling multiple `K1..K8` parameters simultaneously.

| Property | Type | Default | Limits | Description |
| :------- | :--: | :-----: | :----: | :---------- |
| `id` | String | `"M1"` | `M1` .. `M8` | Macro identifier. |
| `label` | String | `"Morph"` | - | Interface display label. |
| `value` | Float | `0.0` | `0.0` .. `1.0` | Position of Macro knob. |
| `targets` | Array | `[]` | Max 8 | Mappings defining target parameter scaling. |

---

### Dynamic Bindings Block (`bindings`)

Defines link associations between host modulators and parameter controls.

| Property | Type | Allowed Symbols | Description |
| :------- | :--: | :-------------: | :---------- |
| `symbol` | String | `mod_wheel`, `env`, `pitch`, `lfo_sine`, `lfo_tri`, `lfo_saw`, `lfo_sqr` | Source modulator identifier. |
| `target_param_id` | String | `K1` .. `K8` | Target parameter key. |
| `min` | Float | - | Minimum scaling multiplier. |
| `max` | Float | - | Maximum scaling multiplier. |

---

### UI Block (`ui`)

Defines the visual theme mode and custom color palette for the preset interface. All color tokens are optional standard 6-digit hex strings (`#RRGGBB`).

> Omitted tokens fall back directly to host application system defaults.

| Property | Type | Allowed Values | Description |
| :------- | :--: | :------------: | :---------- |
| `theme_mode` | String | `"auto"` / `"dark"` / `"light"` | Operating system or user theme synchronization mode. |
| `background_color` | String | `#RRGGBB` | Outer window background color. |
| `surface_color` | String | `#RRGGBB` | Editor canvas and container surface color. |
| `accent_color` | String | `#RRGGBB` | Active control fills, focus indicators, and highlights. |
| `text_primary_color` | String | `#RRGGBB` | Standard text label color. |
| `text_secondary_color` | String | `#RRGGBB` | Secondary text and disabled state color. |
| `error_color` | String | `#RRGGBB` | Compiler syntax error highlight color. |

---

## Creating and Packaging

For most users and creators, it is recommended to use Modulate's **built-in preset and pack creator**, which automatically structures preset fields, `pack.json` manifests, bundled audio assets (`data/`), and archive files.

> Build or edit presets and packs manually using the formats below.

### Direct Pack JSON Array

Multiple presets sharing a common `pack_id` can be written into a single, top-level JSON array inside a standalone file (e.g., `Custom Pack.json`). The audio engine directly parses array-based JSON files and registers all contained presets into the host browser catalog:

```json
[
  {
    "version": "1.1.0",
    "metadata": {
      "name": "string",
      "author": "string",
      "category": "string",
      "pack_id": "string",
      "description": "string"
    },
    "groovebox": { "...": "see Groovebox Block above" },
    "master_fx": { "...": "see Master FX Block above" },
    "dsp": { "...": "see DSP Block above" },
    "controls": ["see Controls Block above"],
    "macros": ["see Macros Block above"],
    "bindings": ["see Bindings Block above"],
    "ui": { "...": "see UI Block above" }
  }
]

```

### Pack File Archives (`.modpack` / `.zip`)

For larger collections, commercial packs, or packs that bundle audio samples (`data/`) or artwork images, organize files into a folder structure.

#### Directory Structure

Organize your project directory with a `pack.json` manifest, individual preset JSON files, optional bundled audio samples under `data/`, and cover artwork:

```text
MyCustomPack/
├── pack.json               # Pack manifest file
├── cover.png               # Cover image artwork (PNG/JPG)
├── Preset 1.json           # Preset 1
├── Preset 2.json           # Preset 2
├── Preset 3.json           # Preset 3
└── data/                   # Optional bundled audio samples referenced by presets
    └── loop.wav

```

#### Pack Manifest (`pack.json`)

```json
{
  "pack_id": "string",
  "title": "string",
  "vendor": "string",
  "version": "1.0.0",
  "description": "string",
  "is_premium": true
}

```

---

## Exporting and Installing

Modulate presets and packs can be deployed as standalone single-preset files, sample-bundled `.mod/.zip` archives, consolidated multi-preset `JSON` arrays, or `.modpack/.zip` pack archives.

### Single Preset Files (`.json` / `.mod` / `.zip`)

Save an individual preset schema object directly into a `.json` file when no external audio samples are referenced.

> When a preset references external sample files (`groovebox.synths.<voice_key>.sample_slot.sample_path`), exporting produces a compressed archive (`.mod` or `.zip`) containing the preset `.json` and bundled sample files under `data/` (with sample_path rewritten to relative bundle paths such as `data/<sample>`).

### Pack JSON Arrays (`.json`)

Save a JSON array containing multiple preset schema objects (sharing a common `pack_id`) directly into a single `.json` file.

### Archive Packs (`.modpack` / `.zip`)

1. Select all files and folders inside your pack directory, including `pack.json`, **preset JSON files**, `data/`, and **artwork**.
2. Compress the items directly into a standard `.zip` file.
3. *(Optional) Change the file extension from `.zip` to `.modpack` for brand consistency.*

> For archive packs, ensure `pack.json` resides at the top level of the archive rather than inside an extra nested subfolder. Using the built-in preset and pack creator is recommended so `pack.json` placement, relative `data/` sample paths, and archive extensions are generated without manual packaging errors.

### Installation Directories

#### Standalone Presets & Direct Pack JSON Files (`.json`)

- **Windows:** `%APPDATA%\Modulate\Presets\`
- **macOS:** `~/Library/Application Support/Modulate/Presets/`
- **Linux:** `~/.local/share/Modulate/Presets/` or `$XDG_DATA_HOME/Modulate/Presets/`

#### Imported Archive Packs (`.modpack` / `.zip` / unpacked folders)

- **Windows:** `%APPDATA%\Modulate\Packs\`
- **macOS:** `~/Library/Application Support/Modulate/Packs/`
- **Linux:** `~/.local/share/Modulate/Packs/` or `$XDG_DATA_HOME/Modulate/Packs/`

> Legacy `UserPresets` and `ImportedPacks` folders are automatically migrated into `Presets` and `Packs` when accessed.

---

## Author

Pranav Pandey

[![GitHub](https://img.shields.io/github/followers/pranavpandey?label=GitHub&style=social)](https://github.com/pranavpandey)
[![Follow on Twitter](https://img.shields.io/twitter/follow/pranavpandeydev?label=Follow&style=social)](https://twitter.com/intent/follow?screen_name=pranavpandeydev)
[![Donate via PayPal](https://img.shields.io/static/v1?label=Donate&message=PayPal&color=blue)](https://paypal.me/pranavpandeydev)

---

## License

```
Copyright 2026 Pranav Pandey

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

```
