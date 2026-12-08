# Miami Metro WireTap

**Category:** Steganography  
**Points:** 150  
**Author:** cortex

## Description

Miami Metro thinks this wiretap recording is just ordinary background noise. But under the forensic microscope—the spectrogram—the frequency patterns tell a much darker story. Find the killer's trophy hidden behind the acoustic veil before I close the case.

## Files

Given to players:

- `audio.mp3`

Author files (not given to players):

- `task.py`
- `flag.txt`

## Tools

Sonic Visualiser / Audacity / sox

## Solution

The description says it: look at the **spectrogram**. The flag is drawn as an image in the audio's frequencies.

1. Open `audio.mp3` in **Sonic Visualiser** (Layer → Add Spectrogram) or **Audacity** (track menu → Spectrogram).
2. If one channel looks empty, use *Split Stereo* and check both.
3. The flag is written across the spectrogram.

Command-line option:
```bash
sox audio.mp3 -n spectrogram -x 3000 -o spec.png
```

## Flag

```
Securinets{s3cur1n3t5_w1ll_n3v3r_g1v3_y0u_uppp}
```
