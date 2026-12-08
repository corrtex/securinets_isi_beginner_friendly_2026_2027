# Frozen Stream

**Category:** Forensics  
**Points:** 100  
**Author:** cortex

## Description

The target server's web traffic was captured mid-transfer, but the corporate data payload isn't sitting in plain sight. Someone tried to smuggle the prize out through a standard browser session by wrapping it in layers of cryptographic ice. Reconstruct the session stream, inspect the transfer contents, and see if you can break past the encryption wrapper.

## Files

Given to players:

- `capture.pcap`

Author files (not given to players):

- `task.py`
- `net.py`
- `flag.txt`

## Tools

Wireshark, base64 / CyberChef

## Solution

Same HTTP traffic as *Clear Text Trail*, but the `/secret` page holds a **Base64** string instead of the flag
(the "cryptographic ice" is just an encoding):

```
<p>U2VjdXJpbmV0c3sxX3RyMTNkX3QwX200azNfMXRfbTByM19zM2N1cjN9Cg==</p>
```

1. Wireshark → filter `http` → open the response to `GET /secret`.
2. Decode it (CyberChef *From Base64*, or):
   ```bash
   echo U2VjdXJpbmV0c3sxX3RyMTNkX3QwX200azNfMXRfbTByM19zM2N1cjN9Cg== | base64 -d
   ```

## Flag

```
Securinets{1_tr13d_t0_m4k3_1t_m0r3_s3cur3}
```
