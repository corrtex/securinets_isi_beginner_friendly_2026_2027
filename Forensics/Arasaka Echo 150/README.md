# Arasaka Echo

**Category:** Forensics  
**Points:** 150  
**Author:** cortex

## Description

An Arasaka corporate terminal got infected with a stealthy backdoor that bypassed standard egress filters entirely. Rather than making a normal connection, the compromised host was instructed to whisper its secrets outward packet by packet across the echo lines. Trace the network stream and look closely at what each little request is carrying across the wire.

## Files

Given to players:

- `ping.pcap`

Author files (not given to players):

- `task.py`
- `net.py`
- `flag.txt`

## Tools

Wireshark / tshark, xxd

## Solution

The "echo lines" are ICMP ping. The pings from the infected host `10.0.0.5` carry **one character each** in their payload.

1. Wireshark → filter `icmp.type == 8 && ip.src == 10.0.0.5` and read the 1-byte data of each request in order.
2. Or extract everything at once:

```bash
tshark -r ping.pcap -Y "icmp.type==8 && ip.src==10.0.0.5" -T fields -e data.data | xxd -r -p
```

## Flag

```
Securinets{p1ng_1s_tr4c4bl3_by_g00d_n3trunn3r5}
```
