# Decoding

**Category:** Steganography  
**Points:** 100  
**Author:** cortex

## Description

L's digital communications are never written in plain sight—every transmission is heavily masked to stay one step ahead of Kira. Inspect the digital trail left behind to find his hidden memo and decode the truth before it vanishes.

## Files

Given to players:

- `deathnote.jpg`

Author files (not given to players):

- `flag.txt`

## Tools

strings, base64 / CyberChef

## Solution

1. `strings deathnote.jpg` shows a **Base64** string hidden in the file:
   ```
   U2VjdXJpbmV0c3trMXI0X2M0bnRfZjFuZF90aDNfZmw0Z30K
   ```
2. Decode it (CyberChef *From Base64*, or):
   ```bash
   echo U2VjdXJpbmV0c3trMXI0X2M0bnRfZjFuZF90aDNfZmw0Z30K | base64 -d
   ```

## Flag

```
Securinets{k1r4_c4nt_f1nd_th3_fl4g}
```
