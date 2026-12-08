# Identity Crisis

**Category:** Forensics  
**Points:** 100  
**Author:** cortex

## Description

Is it a text file? Is it an image? Is it a bomb threat? Don't trust what the file extension tells you. Inspect it to discover its true identity before making a move.

## Files

Given to players:

- `report.png`

Author files (not given to players):

- `task.py`
- `flag.txt`

## Tools

file, any PDF viewer

## Solution

Don't trust the extension: `report.png` is really a **PDF**.

```bash
file report.png          # PDF document, version 1.4, 2 pages
mv report.png report.pdf
```

Open it. Page 1 is a boring quarterly report. Page 2 (*Appendix*) has the flag. The text is drawn as an image,
so `pdftotext` won't find it: you have to look at the page.

## Flag

```
Securinets{n3v3r_tru5t_f1l3_3xt3ns1on5}
```
