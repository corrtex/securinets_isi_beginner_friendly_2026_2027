# Red John Traffic

**Category:** Forensics  
**Points:** 200  
**Author:** cortex

## Description

Patrick Jane noticed a suspicious encrypted network stream originating from a terminal inside the California Bureau of Investigation headquarters. Before the mole could sever the connection, agents intercepted the network dump along with a temporary session log left in the local memory cache.
Red John leaves clues everywhere—even in the encrypted noise. Decrypt the traffic and find out what message was sent before the smiley face appears.

## Files

Given to players:

- `secure.pcap`
- `sslkeys.log`

Author files (not given to players):

- `flag.txt`

## Tools

Wireshark / tshark

## Solution

The traffic is HTTPS (TLS), but the "session log left in memory" is a **TLS key log** (`sslkeys.log`, the
`SSLKEYLOGFILE` format), which lets Wireshark decrypt it.

1. Wireshark → **Edit → Preferences → Protocols → TLS** → *(Pre)-Master-Secret log filename* → `sslkeys.log`.
2. Filter `http`: the decrypted traffic shows a `GET /flag.txt`. Follow the stream (**Follow → TLS Stream**) or export it
   with **File → Export Objects → HTTP**.

```bash
tshark -r secure.pcap -o tls.keylog_file:sslkeys.log -qz follow,tls,ascii,0
```

## Flag

```
Securinets{r3d_j0hn_l1k3s_t0_l34v3_h1s_s3cr3t5}
```
