# Cell Games

**Category:** Steganography  
**Points:** 150  
**Author:** cortex

## Description

“Perfect... I have attained perfection.”

Before launching the Cell Games broadcast across the globe, the ultimate bio-android intercepted a classified Capsule Corp diagnostic recording and modified it. The public file looks like a standard, harmless piece of media, but tech analysts suspect Cell hid his ultimate schematic blueprint deep inside the binary structure.

Find the hidden payload, breach Cell's security encryption, and extract the flag before time runs out. The fate of Earth depends on it!

## Files

Given to players:

- `cell.jpg`

Author files (not given to players):

- `cell_final_form.zip (the carved zip)`
- `flag.txt`

## Tools

binwalk, exiftool, unzip

## Solution

1. `binwalk cell.jpg` shows an **encrypted ZIP** (with `flag.txt`) appended after the JPEG at offset `0x14EBF`.
2. Carve it: `binwalk -e cell.jpg` (or `dd if=cell.jpg of=cell.zip bs=1 skip=85695`).
3. The password is in the JPEG comment:
   ```
   exiftool cell.jpg   →  Comment: My name is 'P3rf3ct_C3ll' and I'd like to say HELLO
   ```
4. Unzip with it:
   ```bash
   unzip -P P3rf3ct_C3ll cell.zip && cat flag.txt
   ```

## Flag

```
Securinets{y0u_4r3_31th3r_p3rf3ct_0r_y0u_4r3_n0t_m3}
```
