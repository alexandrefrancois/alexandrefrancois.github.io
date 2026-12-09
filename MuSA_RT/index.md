---
title: MuSA_RT
description: by Alexandre R.J. François
hide_title: true
---

<section class="media-block media-block--plain">
  <div class="media-block__media">
    <img src="assets/images/square.png" alt="MuSA_RT" width="160" />
    <a class="app-badge" href="https://apps.apple.com/app/musa-rt/id506866959">
      <img alt="Download on the App Store" src="/assets/images/Download_on_the_App_Store_Badge_US-UK_RGB_blk_092917.svg" width="160" />
    </a>
  </div>
  <div>
    <p class="media-block__title">MuSA_RT</p>
    <p class="media-block__text">An animated visual representation of tonal patterns - pitches, chords, and key - in music as it is being performed.</p>
  </div>
</section>

<section class="media-block">
  <div class="media-block__media">
    <iframe width="560" height="315" src="https://www.youtube.com/embed/I3Ytz6oTPgs?si=nand1MMXGpkJZnsb" title="MuSA_RT video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <div>
    <p class="media-block__title">Tonal analysis in real time.</p>
    <ul class="feature-list">
      <li>Applies music analysis algorithms rooted in <a href="https://en.wikipedia.org/wiki/Elaine_Chew">Elaine Chew</a>'s <a href="https://en.wikipedia.org/wiki/Spiral_array_model">Spiral Array model of tonality</a>.</li>
      <li>Analyzes microphone input to estimate pitch names, tonal context, triads, and keys as music unfolds.</li>
      <li>Animates tonal entities in a 3D visualization space with smooth camera movement.</li>
      <li>Includes an experimental Augmented Reality mode on compatible devices.</li>
    </ul>
  </div>
</section>

## Quick Start

<div class="guide-image">
  <img src="assets/images/hero.png" alt="MuSA_RT 3D" width="100%"/>
</div>

1. Start the app and give the app access permission to the microphone when prompted
2. Play some music (or sing?): MuSA_RT should start reacting.

## Spiral Array

The Spiral Array Model is a geometric model of tonality invented by Elaine Chew.

Pitch, triads and keys correspond to locations in the 3D space contained inside the outer spiral (pitches). Pitches along the pitch spiral are separated by a perfect 5th; a given pitch is separated from the pitch directly above by a major 3rd. Major triads are therefore compact upright triangles. Similarly, minor triads are compact triangles. Centers of Effect track the long term (key and spelling) and short term (triad) tonal context.

<div class="guide-image">
  <img src="assets/images/3D-spiral-array.png" alt="Spiral Array model of tonality" width="100%"/>
</div>

## User Guide

Version 4.0.0

This version features a refreshed UX and uses a frequency tracking resonator bank to compute chroma in real-time from live audio or audio file, as input to MuSA's CEG algorithm.
MIDI input, streaming between MuSA_RT instances on multiple devices and experimental AR mode remain unchanged.

To open the menu, tap the hamburger icon in the top right of the screen.

<div class="guide-image-grid" markdown="1">
  [<img src="assets/images/menu.png" alt="MuSA_RT Menu"/>](assets/images/menu.png)
</div>

To try out the Augmented Reality mode, tap on "[AR]" in the menu (available only if the device supports AR).

Note: MuSA_RT requires a microphone or some audio input device in order to function in Audio mode, or a MIDI input device to function in MIDI mode. MuSA_RT does not generate sound.

### Input

Select and configure **Audio** (live audio), **Audio from file**, **MIDI** or **Remote** input.
The legacy options **FFT** (live audio) and **FFT from file** remain available for comparison.

#### Audio

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/input-audio.png" alt="Audio input"/>](assets/images/input-audio.png)
</div>

Select an audio input device from the dropdown list.  
Visualize activation levels for pitch classes, computed from tracking chromagram data.  
Visualize tracking chromagram: pitch classes on the vertical axis, from C (bottom) to E (top), and time on the horizontal axis; brightness represents power, normalized per time slice. The stack on the right shows the current temporal slice of the spectrogram with octaves on the horizontal axis (increasing left to right). Tap on chromagram or stack to toggle the stack.

#### Audio from file

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/input-audio-from-file-pick.png" alt="Audio input from file: pick file"/>](assets/images/input-audio-from-file-pick.png)
[<img src="assets/images/input-audio-from-file-play.png" alt="Audio input from file: play"/>](assets/images/input-audio-from-file-play.png)
[<img src="assets/images/input-audio-from-file-playing.png" alt="Audio input from file: playing"/>](assets/images/input-audio-from-file-playing.png)
</div>

Tap on the note icon to open a file picker and select an audio file for input.  
When the file is ready use the play, pause and stop buttons to control playback.  
Tap the note icon to select another file.

#### MIDI

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/input-midi.png" alt="MIDI input"/>](assets/images/input-midi.png)
</div>

View connected MIDI devices. To connect to a Bluetooth MIDI device, tap the antenna button. Set the Bluetooth device in pairing mode. When the device appears in the list, tap the "Not Connected" label to connect.

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/input-midi-bt-scan.png" alt="MIDI input: scan"/>](assets/images/input-midi-bt-scan.png)

[<img src="assets/images/input-midi-bt-not-connected.png" alt="MIDI input: BT device not connected" width="200"/>](assets/images/input-midi-bt-not-connected.png)  
[<img src="assets/images/input-midi-bt-connected.png" alt="MIDI input: BT device connected" width="200"/>](assets/images/input-midi-bt-connected.png)

[<img src="assets/images/input-midi-bt-session.png" alt="MIDI input: BT session" width="200"/>](assets/images/input-midi-bt-session.png)

</div>

For input activation modeling, choose whether to use sustain pedal signal, and whether to apply an activation decay.
The time constant determines how fast the activation decays (the larger the time constant, the slower the decay).

**Sampling rate**: the frequency of sampling MIDI state for tonality analysis. Reducing the sampling rate reduces the computing load.

**Decay sampling rate**: the frequency of update for decaying activation; only affects smoothness of decay, does not affect the dynamics set via the time constant.

#### Remote

Connect to a [MuSA_RT streaming server](#streaming) to render the results of the analysis performed remotely. Server and receiving devices must be connected to the same local network.

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/input-remote.png" alt="Remote input: scan QR code"/>](assets/images/input-remote.png)
</div>

Tap the QR code icon on the right to scan the QR code on the [Streaming](#streaming) screen on the serving device to connect directly.  
Alternately, enter the server URL manually and tap the antenna on the left to connect.  
When connected, tap the antenna again to disconnect.

#### FFT and FFT from file (Legacy)

Both FFT and FFT from file input options are still available for comparison with the tracking chromagram audio input.
The FFT and FFT from file input options behave similarly to those for Audio and Audio from file as described above.

### Visuals Settings

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/settings-visuals.png" alt="Visuals settings"/>](assets/images/settings-visuals.png)
</div>

#### Pitch / Triad / Key

Select and configure the objects presented in the 3D visualization: pitches, triads, key and associated Center of Effects (CEs).

#### Orientation

**Face labels inward**: when enabled, the pitch labels face towards the axis of the spirals and if **orient** is on, the spiral array rotates to show the active triad on the far side (from the viewpoint adopted in the 3D view), like in the original MuSA_RT. If this switch is off, the labels face outward and the active triad would be displayed in front, a setting more suitable for the AR scenario.

**Orient**: when enabled, the model smoothly rotates so that the currently active triad (if any) faces the "front" of the array in AR (corresponds to the user's viewpoint in 3D mode)

**Adjust height**: when enabled, the Spiral Array smoothly moves vertically so the active triad remains centered at a reference height, and remains vertically centered in the 3D view.

The **movement** time constant determines how fast the motion occurs (the larger the time constant, the slower the motion)

#### Background

Select **dark/light/auto** background mode.

### Spiral Array Settings

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/settings-spiral-array.png" alt="Spiral Array settings"/>](assets/images/settings-spiral-array.png)
</div>

Adjust the parameters of the tonal analysis model.

**Activation threshold**: ignore activation values that are below the threshold (noise)

**Time constants for CE computations**: lower values make the object more responsive, higher values make the objects more stable. **Adapt** affects how the object reacts to signal, **decay** affects how quickly the object fades away in the absence of signal.  
For example, to make active triad tracking more responsive, decrease the time constant value for Triad CE Adapt.

### Streaming

Stream local analysis results to connected MuSA_RT instances in remote input mode.
Server and clients must be connected to the same local network.

<div class="guide-image-grid" markdown="1">
[<img src="assets/images/streaming-not-started.png" alt="Streaming: start server"/>](assets/images/streaming-not-started.png)
[<img src="assets/images/streaming-started.png" alt="Streaming"/>](assets/images/streaming-started.png)
</div>

Start server. The screen shows the URL for the server, the number of connected clients.

Disable local rendering if not needed to reduce computation load on the serving device.  
Enable streaming instant center of effect data if desired. This is a high frequency event that is only needed if the clients opt to display the instant CE.

Scan the QR code on a client device in [remote input mode](#remote) to connect directly.

## Privacy Policy

The MuSA_RT app does not collect or share your personal information.

## Credits

MuSA_RT Copyright 2012-2026 Alexandre R. J. François.

MuSA_RT 1.0, released in 2012, was originally commissioned by Elaine Chew's [MuCoaCo Lab](http://mucoaco.blogspot.com) as part of the [Music on the Spiral Array . Real Time](http://musa-rt.blogspot.com) (MuSA.RT) project, and as companion software to her Springer ORMS Series book [Mathematical and Computational Modeling of Tonality: Theory and Applications (2014)](https://link.springer.com/book/10.1007/978-1-4614-9475-1).

Watch [Elaine Chew talk about using mathematical and software tools to analyze music](https://www.youtube.com/watch?v=4GPwVNPuKuA).

### Libraries

MuSA_RT gratefully uses the following libraries:

- [AudioKit v5](https://github.com/AudioKit/AudioKit) for audio and MIDI input and for low level audio processing (FFT)
- [CodeScanner](https://github.com/twostraws/CodeScanner) for QR code scanning
- [Oscillators](https://github.com/alexandrefrancois/Oscillators) for low level audio processing with a tracking resonator bank
