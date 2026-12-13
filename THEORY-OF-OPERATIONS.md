# Theory of operations (condensed)

Post-quantum authentication for a Meshtastic LoRa mesh, plus a small command language that still gets through when the
link is failing. Research + host simulator; nothing has been measured on radios yet.

## 1. The problem

- A Meshtastic frame is 255 B; after headers a fragment carries **227 B**.
- Stock channel encryption is AES-CTR **with no MAC**: anyone holding the channel key can forge packets.
- A post-quantum signature (ML-DSA-87, FIPS 204) is **4,627 B = 21 fragments ≈ 44 s of LONG_FAST airtime**.
  Signing every packet is impossible on a shared, slow channel (US Part 15 has no duty-cycle limit, but every
  node shares one channel).

## 2. The idea: sign rarely, MAC always, prove later (TESLA)

```
 provisioning      once per epoch (24 h)             every packet                 a few seconds later
 ───────────── → ─────────────────────────── → ──────────────────────────── → ──────────────────────────
 ML-DSA-87 ID      ML-DSA-87 signs the anchor:      24 B HMAC-SHA-384 tag with    sender discloses that
 P-384+ML-KEM-1024 the tip of a one-way hash        this interval's chain key     interval's key (75 B key
 key establishment chain of per-interval keys       (key still secret) + 9 B      packet); receiver checks
                   (4,736 B, 0.05 % of channel)     selector = 33 B (15 % of a    key -> anchor, then the
                                                    fragment)                     buffered packets' tags
```

1. **Provisioning (pairing):** each node gets an ML-DSA-87 identity; keys are agreed with a hybrid P-384 + ML-KEM-1024
   exchange. This is the only expensive step besides the daily anchor.
2. **Anchor (once per epoch):** the sender builds a hash chain K_n → … → K_0 (each key is the hash of the next) and
   signs K_0 with ML-DSA-87. The signed anchor is split into **Reed-Solomon pieces (k = 22 × 227 B)** and spread over
   time and over paths; any 22 good pieces rebuild it (≈ 33/40/49 pieces needed at 90/80/70 % piece success).
3. **Packets:** every packet carries a short **HMAC tag made with the key for its 10 s interval**, which nobody else
   knows yet.
4. **Disclosure:** that key is published a fixed delay later (d = 6 intervals). Receivers hash it back to the signed
   anchor (proving it is the sender's), then check every buffered packet from that interval.
5. **Result:** post-quantum authenticity for every packet at 33 B of overhead and one signature per day. Packets verify
   after **≈ 100 s on LONG_FAST** or **≈ 30 s on a 500 kHz preset** (the mesh's own relay latency sets the delay).

## 3. What keeps it safe

- **Time is the attack surface.** A packet only counts if it provably arrived *before* its key could have been
  disclosed. Receivers keep a clock bound that only grows (last trusted sync + crystal drift); trusted sync is a
  KEM-authenticated nonce exchange, then GNSS that is never allowed to step backwards. A 1 s bound is enough on paper; the simulator found a LONG_FAST mesh nonce sync gives about 1.8 s at
  one hop and 30 s at three, so d is sized with δ ≈ 5 s or a 1-hop time source is used (SIM-V0-REPORT.md §2).
  (Stock Meshtastic takes time from unauthenticated packets; we do not.)
- **Forged anchor pieces cause denial, never forgery.** RS error decoding plus hashes of the next epoch's pieces inside
  each signed anchor discard bad pieces. No discrete-log tricks (they are not post-quantum).
- **Algorithms:** ML-DSA-87, P-384 + ML-KEM-1024, HMAC-SHA-384 truncated to 24 B, AES-256, SHA-384 (CNSA 2.0 suite;
  the 24 B tag follows the NSA-authored HMAC-SHA-384-192 example; NSA text does not cover TESLA itself).

## 4. The micro channel: an ASCII opcode language

- **Normal tier:** compact commands in an ordinary Meshtastic text message that any stock app can type and read, e.g.
  `0:Qb Rb3700,81 A.3F87` (query battery, report battery 3.70 V / 81 %, acknowledge). Binary fields use RFC 1924
  base-85; a CRC-16 end mark catches truncation; acting commands carry the 33 B TESLA tag. All-or-nothing parsing.
- **Brownout tier:** when the link is barely alive, up to 32 of the same commands go as 5-bit codes inside a
  **Golay(24,12)** word, repeated across packets. LoRa drops damaged frames whole, so protection comes from repetition
  across packets, time and paths, not from in-frame error correction.

## 5. Paths and spectrum

- **Primary:** the normal mesh on 902–928 MHz (Part 15, licence-free). The design moves the mesh to a 500 kHz preset.
- **Optional second path:** a licence-free broadcaster (≈ 1 W + 6 dBi, SHORT_TURBO) that carries anchor pieces and
  keys; it matches LONG_FAST's link budget.
- **Amateur (ham) path:** personal experiment only, never part of a product (the rules do not clearly allow it).

## 6. Status

Paper research (packs 01–06, S1–S7), decisions D1–D7, a host simulator (`sim/`, TESLA + ML-DSA-87 anchor + RS pieces,
channel and attacks, opcodes) with tests. Bench hardware is chosen; no firmware yet; **no radio measurements yet**.
