---
title: OBS 33.0.3
---

- Scene: A saved screen layout. Switching scenes changes everything shown in your recording at once.
- Source: An individual visual or audio element inside a scene. Sources stack like layers, so items higher in the list appear in front of lower ones.
- Canvas (Preview): The main viewing window showing what your final video will look like.
- Audio Mixer: The panel with volume sliders and color bars for every active sound input.

## Steps

1. Configure Scene and Source
2. Audio
   - OBS -> Preferences -> Audio ->Global Audio Devices -> Mic/Auxiliary Audio -> Select microphone. (keep Desktop Audio set to Disabled)
   - Audio Mixer -> Unmute the Mic
   - Close and open OBS
   - Top-Right MacBook Bar -> Click the Orange Mic Icon -> Voice Isolation
   - Audio Mixer > DropDown Mic -> Filters -> Add Noise Suppression -> RNNoise (good quality, more CPU usage)
   - Audio Mixer > DropDown Mic -> Filters -> Noise Gate -> Close (-38dB); Open (-33dB); Attack (25ms); Hold (200ms); Release (150ms)
   - Audio Mixer > DropDown Mic -> Filters -> Limiter -> Threshold (-6dB); Release (60ms)
3. Tools -> Automatic Scene Switcher
   - Configure `[Scene Name]: Active App`
   - Click 'Start'
4. Scene Transitions
   - Configure (Bottom Right): '+' button: Add transition and name it & '⋮' button: Configure transition
   - Right click scene item -> Transition Override
5. Do a 10-Second Test Recording
6. Recordings: File -> Show Recordings
