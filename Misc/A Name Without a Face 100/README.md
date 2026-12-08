# A Name Without a Face

**Category:** Misc  
**Points:** 100  
**Author:** cortex

## Description

A nameless figure passed through, leaving only whispers, erased records, and three surviving testimonies: The Boy, The Witness, and The Monster.
Follow the trail across all three voices, and uncover the secret.

## Files

Given to players:

- `johan.txt`

Author files (not given to players):

- `task.py`
- `flag.txt`

## Tools

python / CyberChef

## Solution

`johan.txt` has three testimonies: *The Boy*, *The Witness* and *The Monster*. Each line starts with one extra
character glued to the sentence (`Uremembered...`, `jbelieved...`).

1. Take the **first character of every line** in each testimony → three strings.
2. "The truth emerges when the voices speak together": **interleave** them
   (Boy[0], Witness[0], Monster[0], Boy[1], Witness[1], ...).
3. The result is **Base64** without padding. Add `=` padding and decode.

Solver (run it next to `johan.txt`):

```python
import base64
from pathlib import Path

text = Path("johan.txt").read_text(encoding="utf-8")
sections = text.split("=== ")[1:]
streams = []
for section in sections:
    _, body = section.split(" ===", 1)
    chars = [line[0] for line in body.splitlines() if line and not line.startswith("=")]
    streams.append("".join(chars))

encoded = "".join(
    streams[j][i]
    for i in range(max(map(len, streams)))
    for j in range(len(streams))
    if i < len(streams[j])
)
encoded += "=" * (-len(encoded) % 4)
print(base64.b64decode(encoded).decode())
```

## Flag

```
Securinets{y0u_h4v3_f0und_th3_fl4g_but_y0u_h4v3_l0st_y0urs3lf}
```
