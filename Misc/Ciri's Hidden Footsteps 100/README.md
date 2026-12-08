# Ciri's Hidden Footsteps

**Category:** Misc  
**Points:** 100  
**Author:** cortex

## Description

Even the most skilled trackers miss what isn't meant to be seen. Ciri passed through here in haste, leaving a single mark on the landscape. Find where her trail ends and recover the flag.

## Files

Given to players:

- `Ciris_Trail.zip`

Author files (not given to players):

- `Ciris_Trail/ (extracted copy)`
- `flag.txt`

## Tools

ls -la, find

## Solution

On Linux, files and folders starting with `.` are hidden from a plain `ls`.

```bash
unzip Ciris_Trail.zip
ls -la Ciris_Trail/                         # shows .hidden_cellar_passage/
ls -la Ciris_Trail/.hidden_cellar_passage/  # shows .Here_is_ciri.txt
cat Ciris_Trail/.hidden_cellar_passage/.Here_is_ciri.txt
```

Or in one go: `find Ciris_Trail -name ".*" -type f`

## Flag

```
Securinets{F0ll0w_Th3_H1dd3n_Tr41l_Us1ng_W1tch3r_S3ns3s}
```
