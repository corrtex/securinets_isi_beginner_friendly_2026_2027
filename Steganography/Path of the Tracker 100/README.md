# Path of the Tracker

**Category:** Steganography  
**Points:** 100  
**Author:** cortex

## Description

Even a seasoned Witcher knows that tracks and hidden trails leave traces behind. Before you get lost staring at the horizon, inspect the hidden file properties, author tags, and embedded data fields stamped directly into the image's background.

## Files

Given to players:

- `pic.jpg`

Author files (not given to players):

- `flag.txt`

## Tools

exiftool

## Solution

"File properties, author tags, embedded data fields" = **metadata**.

```bash
exiftool pic.jpg
# Artist  : Geralt is proud
# Comment : Securinets{...}
```

## Flag

```
Securinets{m3t4d4t4_1s_th3_w1tch3r5_w4y}
```
