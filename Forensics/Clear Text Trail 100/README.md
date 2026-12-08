# Clear Text Trail

**Category:** Forensics  
**Points:** 100  
**Author:** cortex

## Description

A rogue netrunner browsed through a corporate intranet to grab confidential files before pulling out. Most of the traffic is just routine web noise, but one specific request accidentally fetched a page holding the prized data in plain text. Follow the browser session streams and look for the response that carried more than just standard markup.

## Files

Given to players:

- `capture.pcap`

Author files (not given to players):

- `task.py`
- `net.py`
- `flag.txt`

## Tools

Wireshark / strings

## Solution

The capture has 5 plain HTTP sessions to `blog.local`: `/`, `/about`, `/contact`, `/secret` and `/` again.
HTTP is unencrypted, so the responses can be read directly.

1. Wireshark → filter `http` → **Follow → TCP Stream** on the `GET /secret` request,
   or **File → Export Objects → HTTP**.
2. The response body is `<p>Securinets{...}</p>`.

```bash
strings capture.pcap | grep Securinets
```

## Flag

```
Securinets{http_15_n0t_s0_s3cur3_4m_1_r1ght}
```
