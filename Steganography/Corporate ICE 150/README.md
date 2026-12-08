# Corporate ICE

**Category:** Steganography  
**Points:** 150  
**Author:** cortex

## Description

We intercepted a corrupted audio transmission bleeding through the corporate firewall of Securinets Corp's grid. Our netrunners suspect it's a dead-drop audio beacon left behind by an underground rogue AI.
The signal pulses at a steady 700Hz frequency, carrying archaic binary-style tones across the darknet sub-channels. Tune your decoders, lock onto the frequency, and extract the flag before corporate ICE traces our connection.

## Files

Given to players:

- `audio.wav`

Author files (not given to players):

- `task.py`
- `flag.txt`

## Tools

Audacity, Morse audio decoder / CyberChef

## Solution

The 700 Hz beeps are **Morse code** (dot = 80 ms, dash = 240 ms).

1. Decode the audio, e.g. with CyberChef (*Open file* → listen and transcribe), an online audio Morse decoder
   (morsecode.world → *Adaptive Audio Decoder*), or by reading the dots and dashes off the waveform in Audacity.
2. Morse has no lowercase and no curly braces. Both braces are sent as `-.--.-` (`)`), so the decoded text is:
   ```
   SECURINETS)D1D_Y0U_4CTU4LLY_L1ST3N_0R_JUST_US3_CYBERCHEF)
   ```
3. Rebuild it in the flag format: `Securinets{...}` with the content in lowercase.

## Flag

```
Securinets{d1d_y0u_4ctu4lly_l1st3n_0r_just_us3_cyberchef}
```
