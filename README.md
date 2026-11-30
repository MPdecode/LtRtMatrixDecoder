# LtRt Matrix Decoder with Logic Steering

## Overview

The **LtRt Matrix Decoder with Logic Steering** is an experimental JSFX plugin designed for decoding 2.0 LtRt (Left Total, Right Total) matrix-encoded audio, such as Dolby Stereo, into 4.0 LCRS (Left, Center, Right, Surround), packaged within a 5.1 container. This plugin aims to emulate the logic-based steering techniques found in cinema sound processors, drawing inspiration from Dolby's white papers and the pioneering matrix decoding work by Jim Fosgate. 

The plugin has been tested against industry equipment, including a Dolby Surround Decoder Unit Model SDU4. 

## Background

Film industry guidelines advise against the use of matrix-encoded audio in distributed DCPs (see https://registry-page.isdcf.com/audioconfigs/). In addition, distributing DCPs with only 2.0 audio is generally considered poor practice: for example, the Academy Awards submission specifications explicitly require a minimum of three audio channels (Left, Right, Center) for non-mono.

To support archive and exhibition workflows where the only available source masters are 2.0 LtRt tracks, this project was initiated to provide an accessible and efficient method for deriving LCRS channels.

## Features

- Decodes 2.0 LtRt into 4.0 LCRS, mapped to 5.1 SMPTE channel order (L, R, C, LFE, LS, RS). The LFE channel is left empty, and the mono Surround signal is sent to both LS and RS.
- Includes an LRC-only mode for decoding without surround output, ideal for 3.0 playback scenarios. Like Full Logic mode it is constant-power, and out-of-phase content stays in L/R at exactly its encoded level.
- Logic-based steering, calibrated against hardware: levels, dialogue separation and steering timing match to within about 1 dB on the material tested.
- Constant-power matrix: unsteered (diffuse) sound is shared equally between all five outputs, so overall level stays steady whether or not anything is being steered.
- Steering eases back towards the passive matrix on quiet passages, so hiss and reverb tails are not steered.
- Optional surround noise-reduction decoding.
- Applies an optional soft clipper to prevent distortion by smoothly limiting output signals.
- Does not use FFTs, thereby avoiding the artifacts typically associated with that type of audio processing.
- Provides adjustable parameters via sliders for fine-tuning the decoding process.
- Includes a graphical user interface (GUI) with real-time visualization of output levels and steering direction.

## Slider Controls

The plugin offers the following sliders for customization:

- **Surround Delay (ms)** (0–50 ms, default: 20 ms): Adjusts the delay applied to the surround channel, with a default of 20 ms per Dolby's guidelines.
- **Bass Crossover (Hz)** (0–200 Hz, default: 0 Hz): Frequencies below this point are passively decoded instead of steered. At 0 Hz (default) the full band is steered, as on the Dolby SDU4 decoder.
- **Control Low Cut (Hz)** (20–500 Hz, default: 200 Hz): High-pass cutoff for the control signal used by the steering logic.
- **Control High Cut (Hz)** (5000–15000 Hz, default: 10000 Hz): Low-pass cutoff for the control signal used by the steering logic.
- **Surround Low Pass Filter (Hz)** (5000–10000 Hz, default: 7000 Hz): Applies a low-pass filter to the surround channel, with a default of 7000 Hz per Dolby's guidelines.
- **Mode** (Full Logic LRCS (5.1) or LRC, default: Full Logic LRCS): Selects 4.0 LRCS decoding (5.1 output) or LRC decoding (no surround output). Both modes output in SMPTE channel order.
- **Steering Strength** (0–2, default: 1.5): Controls how completely a dominant source is cancelled from the other outputs. 1.5 closely matches the performance of the SDU4 and is now the default. 
- **Output Gain (dB)** (-20–0 dB, default: -3 dB): Adjusts the overall output gain for all channels.
- **Surround Level (dB)** (-20–0 dB, default: -3 dB): Applies additional gain to the mono surround channel (in LS and RS), on top of the Output Gain. The default value of -3 dB aligns with Dolby's 5.1-Channel Production Guidelines.
- **Soft Clip** (Off/On, default: Off): Enables or disables the Soft Clip function.
- **Show/Hide GUI** (Off/On, default: On): Toggles the graphical interface, which displays output level meters for FL, FR, C, and S, and a plot of the steering direction.
- **Surround Noise Reduction** (Off/On, default: Off): A basic decode of the modified B-type-style noise reduction applied to the surround in some Dolby Stereo encodes.

## Installation and Usage

- Copy the JSFX script file to your DAW's JSFX plugin directory (e.g., REAPER's Effects folder).
- Make sure your project is set to 5.1 output to enable Full Logic decoding. In REAPER, configure both the Master Track and the LtRt track for 6 channels.
- Load the plugin in your DAW as a JSFX effect on the track containing LtRt audio.
- Adjust sliders to fine-tune the decoding process based on the source material and listening environment.
- A short video showing how to use the plugin in REAPER (filmed with v0.2) is available here: https://youtu.be/ALxuYXoHfls
- If your preferred DAW does not support JSFX, you can still use it through the AU, CLAP, or VST3 plugin hosts available here: https://github.com/JoepVanlier/ysfx.

### Upgrading from an older version

- REAPER keeps the slider values saved with each instance, so existing projects keep an older version's settings. To use the new defaults, reset the plugin's parameters or insert a fresh instance.

## Notes

- Steering Strength balances subtle against aggressive channel separation. 1.5 closely matches the SDU4; 2 gives increased separation.
- In the plugin, the channel ID corresponds to the SMPTE channel order it outputs (e.g. LRCS).
- Use the GUI (when enabled) to monitor output levels and the logic steering direction in real time, plotted on an X-Y axis: X for left/right movement and Y for front/back movement.
- As this plugin aims to emulate the logic steering found in some cinema sound processors, you may notice certain audio artifacts that are an inherent characteristic of this type of matrix decoding, especially when using higher Steering Strength settings.
- Although this plugin was primarily developed to decode 2.0 LtRt, it can also be used to upmix standard stereo audio. However, results may vary, so please monitor the output carefully. When working with audio that is not matrix-encoded, it is advisable to use the LRC mode to generate a center channel for 3.0 playback, and to switch Surround Noise Reduction off.

## Version History

### v0.4

A major update with new features. The core logic has been reworked to more closely match the performance of post-production matrix decoders and cinema sound processors. Going forward, previous versions will remain in the repo. 

- **Matrix:** the Fosgate-inspired coefficients have now been replaced by a constant-power matrix.
- **Steering law:** each steering gain is now based on the ratio of the weaker to the stronger level on its axis, rather than on a dB difference. Steering Strength scales it (2 = full cancellation of a dominant source; 1.5, the new default, follows the SDU4).
- **Steering detectors:** short level averages with a 40 ms memory, which lets go quickly only for the direction currently steered to. Swaps between opposite directions stay fast, while moves between axes settle more gradually. Steering fades in over the first 6 dB of dominance, so diffuse sound is not steered at random.
- **Low-level threshold:** steering eases back to the passive matrix below about −45 dBFS.
- **Surround Noise Reduction (new):** decodes the surround noise reduction used in some Dolby Stereo encodes. Please note this is a basic implementation: quiet surround content has its treble (above ~1 kHz) turned down by up to 6 dB, loud surround content is left alone. It is a simplified approximation, not a full B-type decoder; where accuracy matters, leave it off and apply a dedicated B-type decoder to the surround output instead.
- **Surround level**: unsteered surround content (ambience, score) now plays about 3 dB louder than in v0.3, matching the SDU4; hard surround effects are unchanged.
- **LRC mode:** now constant-power, like Full Logic mode. There is no surround steering: surround content stays in L/R at exactly its encoded level, while in-phase content rests at 0.7071 and is steered as in Full Logic mode. The v0.3 cross-feed, which played surround content 1.3 dB hot, is gone.
- **Defaults:** Bass Crossover 0 Hz (full-band steering) and Steering Strength 1.5. The passive bass matrix now matches the unsteered mid matrix, so the bands sum flat when the crossover is used.

### v0.3

- Updated the GUI to more accurately reflect LRC mode. The Steering Direction meter now shows steering within the L, F and R plots, with B (back) now greyed out.
- Underlying DSP code remains the same.

### v0.21

- Minor update changing two default values.
- Soft clip is now disabled by default.
- Steering strength now defaults to 2 to more closely align with the performance required for film audio.

### v0.2

- Updated bass crossover to a **Linkwitz-Riley 4th-order (LR4)** design for improved phase alignment and flat summation between low and mid/high bands.
- Made the soft clip function optional.
- Minor code cleanup and improved readability.

### v0.1

- Original release.

## Disclaimer

- This plugin is experimental and provided as-is. It is designed to decode LtRt matrix-encoded surround audio, but its performance and accuracy cannot be guaranteed.
- By using this plugin, you acknowledge that it is a work-in-progress and may contain bugs or limitations. Feedback and testing are welcome to help improve future versions.
- Dolby, Dolby Stereo and Pro Logic are trademarks of Dolby Laboratories. This project is not affiliated with or endorsed by Dolby.

## Acknowledgments

This is a personal project developed by T.J. Vincent, inspired by technical white papers published by Dolby and the matrix decoding work of Jim Fosgate. From v0.4 the plugin is calibrated against industry equipment, including a Dolby SDU4, with fine-tuning and refinement measured in a Claude testing environment.

## License

See the `LICENSE` file for details.
