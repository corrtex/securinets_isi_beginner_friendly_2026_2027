# Needle in a Haystack

**Category:** Steganography  
**Points:** 100  
**Author:** cortex

## Description

Finding a single clue among hundreds of fake CBI case notes and witness statements sounds impossible. Don't waste time reading every line—use a trusty pattern-matching text search command to scan the haystack for the needle.

flag format: Securinets{...}

## Files

Given to players:

- `redjohn.png`

Author files (not given to players):

- `task.py`
- `flag.txt`

## Tools

strings, grep

## Solution

5000 lines of random junk text are appended to the image, with the flag hidden in the middle.
Don't read it: search for the flag format.

```bash
strings redjohn.png | grep "Securinets{"
```

## Flag

```
Securinets{th3r3_1s_n0_5uch_th1ngs_4s_psych1cs}
```
