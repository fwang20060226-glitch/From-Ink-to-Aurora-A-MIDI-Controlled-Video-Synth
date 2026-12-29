# From Ink to Aurora: A MIDI-Controlled Video Synth

I play this instrument with eight faders. The music sets three layers in motion, and I decide which ones you see, how they overlap and when to let the screen go dark.

[Watch the performance](https://www.youtube.com/watch?v=B-yMVqfd1V8) · [Process journal](https://dems.asc.ohio-state.edu/index.php/from-ink-to-aurora-a-midi-controlled-video-synth/) · [Download the TouchDesigner project](https://github.com/fwang20060226-glitch/From-Ink-to-Aurora-A-MIDI-Controlled-Video-Synth/raw/refs/heads/main/VideoSynth_MIDI8.toe)

## Play a first phrase

1. Connect a **Korg nanoKONTROL2** over USB. Open `VideoSynth_MIDI8.toe` in TouchDesigner and check that `/project1/midi_in` receives your faders. The patch listens for **CC 1–8 on MIDI channel 1**. If your device sends different numbers, remap the controller or the Select CHOPs.
2. Choose a track you have permission to use in `/project1/music_in`. The original audio is not included. To keep the saved paths, create an `assets` folder next to the `.toe` and save your own MP3 there as `113.mp3`.
3. Start the timeline and open `/project1/final_out`. Raise **7** for master brightness, then bring up **1** until the ink lines appear. Fade in **2** on a beat. Try introducing **3** slowly, then bending the light with **8**.

## Fader map

| Fader / CC | Layer | What changes |
| --- | --- | --- |
| 1 | Ink | Brightness of the black-and-white radial lines |
| 2 | Stars | Brightness of the points and their connections |
| 3 | Aurora | Brightness of the colored glow |
| 4 | Ink | Rotation through a full turn |
| 5 | Stars | Scale of the star field |
| 6 | Aurora | Horizontal position |
| 7 | Master | Brightness of the entire composition |
| 8 | Aurora | Distortion of the glowing forms |

## Inside the instrument

One Audio File In CHOP feeds three components. Each analyzes the same track independently, so a single beat can produce three different responses. I transform and adjust each layer before compositing it over black. The master level comes last.

I prototyped the controls with on-screen sliders. Once I connected the hardware, I used Math CHOPs to give each fader a useful range. The same MIDI travel from 0 to 127 can turn Ink through 360 degrees or scale Stars from 0.2× to 1.2×.

## What I learned on stage

When I played to unfamiliar music, a change in rhythm could be over before I’d decided which fader to reach for. Even with just eight controls, I needed to rehearse when to leave a layer alone. Mapping each fader so I could use its full travel without losing the image made those decisions easier.

Next I’d smooth abrupt fader changes and add one control to restart the track and all three layers together.

*Saved in TouchDesigner 2025.33230 on Windows.* · [Music reference from the performance](https://youtu.be/YBhL2a7CKYQ)
