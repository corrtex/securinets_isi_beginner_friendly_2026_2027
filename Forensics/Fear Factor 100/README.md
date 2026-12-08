# Fear Factor

**Category:** Forensics  
**Points:** 100  
**Author:** cortex

## Description

Patrick Jane found this file sitting on a secure CBI terminal, but trying to open it yields nothing but errors. The data is all there, yet something fundamental at the very beginning has been tampered with and distorted. Figure out what’s missing from the structure and make the file whole again before time runs out.

## Files

Given to players:

- `flag.png`

Author files (not given to players):

- `flag.txt`

## Tools

xxd, hexedit

## Solution

`file flag.png` says `data`. The `IHDR` chunk is there, but the first 8 bytes are `FF FF FF FF FF FF FF FF`
instead of the PNG signature `89 50 4E 47 0D 0A 1A 0A`.

1. Fix the signature with `hexedit`, or:
   ```bash
   printf '\x89PNG\r\n\x1a\n' | dd of=flag.png bs=1 seek=0 conv=notrunc
   ```
2. Open the image: the flag is written at the top.

## Flag

```
SECURINETS{R3D_J0HN_D1D_1T_4G41N}
```
