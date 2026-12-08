# A Quiet Conversation

**Category:** Steganography  
**Points:** 100  
**Author:** cortex

## Description

Even the Dark Knight and his greatest nemesis need to take a break from the chaos to sit down across the table from one another. But don't let the quiet moment fool you—there's always a hidden message passing between them. Take a quick glance at the raw text buried inside this file before things get complicated.

## Files

Given to players:

- `joker.jpg`

Author files (not given to players):

- `flag.txt`

## Tools

strings

## Solution

"Take a quick glance at the raw text buried inside this file" → **strings**. The flag is stored as plain text in the JPEG.

```bash
strings joker.jpg | grep Securinets
```

## Flag

```
Securinets{WHY_S0_S3R10US_JU5T_US3_5TR1NG5}
```
