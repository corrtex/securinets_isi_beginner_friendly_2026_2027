# Matryoshka

**Category:** Misc  
**Points:** 100  
**Author:** cortex

## Description

_(No description file in the folder.)_ A Russian doll: open it, there is another one inside.

## Files

Given to players:

- `doll.zip`

Author files (not given to players):

- `flag.txt`

## Tools

unzip

## Solution

`doll.zip` contains `doll_2.zip`, which contains `doll_3.zip`, and so on (6 levels, no passwords).
The last one contains `flag.txt`.

```bash
f=doll.zip
while unzip -o "$f" >/dev/null; do
  f=$(unzip -Z1 "$f" | head -1)
  [[ $f == *.zip ]] || break
done
cat flag.txt
```

## Flag

```
Securinets{unz1p_4ll_th3_w4y_d0wn}
```
