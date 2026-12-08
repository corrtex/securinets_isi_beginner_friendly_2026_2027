# Two-Face's Secret

**Category:** Steganography  
**Points:** 150  
**Author:** cortex

## Description

Two sides to every coin, and two layers to every image. Harvey Dent's confidential records are locked behind a cryptographic mask, but his security is notoriously flawed. Crack the password protecting the hidden payload before the coin lands on the scarred side.

## Files

Given to players:

- `harvey.jpg`

Author files (not given to players):

- `flag.txt`

## Tools

stegseek / steghide, rockyou.txt

## Solution

The payload is hidden with **steghide**, protected by a weak ("notoriously flawed") password.
Brute-force it with rockyou:

```bash
stegseek harvey.jpg /usr/share/wordlists/rockyou.txt
# [i] Found passphrase: "liverpool"
# [i] Original filename: "flag.txt".
cat harvey.jpg.out
```

(Or `steghide extract -sf harvey.jpg -p liverpool`.)

## Flag

```
Securinets{you_31th3r_d13_4_h3r0_0r_l1v3_l0ng_3n0gh_t0_s33_y0urs3lf_b3c0m3_th3_v1ll41n}
```
