# Ghost Keystrokes

**Category:** Forensics  
**Points:** 100  
**Author:** cortex

## Description

A corpo sysadmin still jacks into the vault through an ancient remote terminal, the kind of legacy uplink no one bothered to wrap in ICE. A netrunner was sniffing the line during his last login. The keystrokes went out one by one, never whole... but the wire remembers everything. Stitch the session back together and find the passcode he typed.

## Files

Given to players:

- `capture.pcap`

Author files (not given to players):

- `task.py`
- `net.py`
- `flag.txt`

## Tools

Wireshark / tshark

## Solution

The "ancient remote terminal" is **Telnet** (port 23). Telnet is unencrypted and sends one keystroke per packet,
so read the whole conversation instead of single packets:

1. Wireshark → filter `telnet` → **Follow → TCP Stream**.
2. The user `sysop` types the flag as the passcode, then runs `ls /vault`.

```bash
tshark -r capture.pcap -qz follow,tcp,ascii,0
```

## Flag

```
Securinets{t3ln3t_k33ps_n0_s3cr3ts}
```
