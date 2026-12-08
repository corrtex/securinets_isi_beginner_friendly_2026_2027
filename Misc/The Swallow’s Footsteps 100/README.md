# The Swallow's Footsteps

**Category:** Misc  
**Points:** 100  
**Author:** cortex

## Description

Geralt of Rivia has been tracking Ciri across the Continent, following every whisper from every place and everyone.Ciri left a hidden message containing her whereabouts.

Searching through this vast web of locations by hand would take a lifetime. Use your terminal navigation and searching skills to locate the genuine message from Ciri before Eredin catches her trail!

## Files

Given to players:

- `task.zip`

Author files (not given to players):

- `task.py`
- `flag.txt`

## Tools

find, grep -r

## Solution

`task.zip` extracts to `Where is Ciri?/`, hundreds of folders (Realm/Region/Location/Spot) full of decoy notes.
Search the whole tree instead of opening folders one by one:

```bash
unzip task.zip
find "Where is Ciri?" -name flag.txt
# or
grep -r "Securinets{" "Where is Ciri?"
```

Path: `Skellige/Undvik/Shipwreck_Bay/Hidden_Compartments/flag.txt`

## Flag

```
Securinets{C1r1_1s_S4f3_1n_K43r_M0rh3n}
```
