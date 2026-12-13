# Post-Quantum Meshtastic (research)

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Status: research preview](https://img.shields.io/badge/status-research%20preview-orange.svg)](#status)
[![Audit: none](https://img.shields.io/badge/external%20audit-none-lightgrey.svg)](SECURITY.md)
[![Family: Post-Quantum Boxcar](https://img.shields.io/badge/family-Post--Quantum%20Boxcar-6f42c1.svg)](https://github.com/SAMLLC-PROD/post-quantum-boxcar)

> **Research preview. Not audited, not for production. Nothing has been measured on radios yet. The amateur (ham)
> radio path is a personal experiment only, never part of a product.**

This repository studies **post-quantum authentication for a Meshtastic LoRa mesh**. A post-quantum signature
(ML-DSA-87, 4,627 B) is 21 Meshtastic fragments and about 44 s of LONG_FAST airtime, far too big to put on every packet.
So each sender signs **once per epoch**: one ML-DSA-87 signature over the tip of a hash chain (a TESLA anchor), cut into
**Reed-Solomon-coded pieces**, any 22 of which rebuild it. Every packet then carries only a **24 B HMAC-SHA-384 tag**
made with a chain key that is disclosed a few intervals later, and receivers check the key back to the signed anchor.
Key establishment is a hybrid **P-384 + ML-KEM-1024** exchange. Alongside it sits an **ASCII opcode micro channel**: a
small command language that rides in ordinary Meshtastic text messages and has a 5-bit, Golay(24,12)-protected
"brownout" tier for when the link is barely alive. The work so far is paper research, design decisions, and a host
simulator with tests.

```
 provisioning           once per epoch (24 h)                 every packet                 ~100 s later (LONG_FAST)
 ML-DSA-87 identity  →  ML-DSA-87 signs hash-chain anchor  →  24 B HMAC tag + 9 B selector  →  key disclosed, checked
 P-384 + ML-KEM-1024    sent as RS pieces (k = 22 × 227 B)    (33 B, ~15 % of a fragment)     against the anchor
```

## How it works

**New here, or not a crypto person? Start with [PLAIN-ENGLISH.md](PLAIN-ENGLISH.md)** (a one-page explainer for
Meshtastic and LoRa hobbyists).

For the technical version, read **[THEORY-OF-OPERATIONS.md](THEORY-OF-OPERATIONS.md)** (two pages). In short:

1. **Sign rarely, MAC always, prove later (TESLA).** One ML-DSA-87 signature per sender per epoch; per-packet
   symmetric tags under delayed key disclosure. Packets verify after about 100 s on LONG_FAST, about 30 s on a 500 kHz
   preset.
2. **Time is the attack surface.** A receiver accepts a packet only if it provably arrived before its key could be
   public, so the clock bound comes from authenticated sources (KEM-authenticated nonce sync, GNSS that never steps
   back), not from unauthenticated mesh time.
3. **Forged anchor pieces cause denial, never forgery.** Reed-Solomon error decoding and hashes of the next epoch's
   pieces inside each signed anchor discard bad pieces.
4. **Micro channel.** ASCII opcodes (base-85 binary fields, a CRC-16 end mark, TESLA tags on acting commands), and a
   5-bit brownout tier repeated across packets, time and paths.

Algorithms: ML-DSA-87, P-384 + ML-KEM-1024, HMAC-SHA-384 truncated to 24 B, AES-256, SHA-384. That is algorithm
alignment with CNSA 2.0 (plus a P-384 hybrid), not certification; no NSA text covers TESLA itself.

## Status

- **Paper research done:** packs 01–06 (Meshtastic today, PQC sizes, airtime, prior art, design options, micro-channel
  test plan) and the split-path packs S1–S7, each with sources, access dates and a "Weak evidence" section.
- **Design decisions D1–D7** recorded in [DECISIONS.md](DECISIONS.md).
- **Host simulator `sim/` V0:** TESLA + ML-DSA-87 anchor + RS pieces, channel and loss models, clock and time-sync
  attacks, the opcode language; results in [SIM-V0-REPORT.md](SIM-V0-REPORT.md). It found two gaps in the paper's
  time bound (report §2).
- **Not done:** no firmware, **no radio measurements**. The bench kit (three boards) is chosen
  ([BENCH-READY-2026-12-06.md](BENCH-READY-2026-12-06.md)); the measurements to run are listed there and in
  [TEST-BACKLOG.md](TEST-BACKLOG.md).

## Quick start (simulator)

Python 3 (tested with 3.12).

```sh
python3 -m venv .venv && .venv/bin/pip install -r sim/requirements.txt
.venv/bin/python -m pytest sim/tests -q
.venv/bin/python -m sim.report        # rewrites SIM-V0-REPORT.md (about a minute)
python3 -I tools/airtime.py           # LoRa airtime tables (stdlib only)
python3 -I tools/split.py             # split-path calculator (stdlib only)
```

`sim/mldsa.py` uses real ML-DSA-87 from the `pqcrypto` package when it is installed. Without it, it falls back to a
clearly marked **stub that is not secure** and exists only so the simulator runs; `sim.mldsa.BACKEND` says which one is
in use.

## Repository map

| Path | What |
|---|---|
| [THEORY-OF-OPERATIONS.md](THEORY-OF-OPERATIONS.md) | the design in two pages |
| [DECISIONS.md](DECISIONS.md) | design decisions D1–D7 |
| [packs/SUMMARY.md](packs/SUMMARY.md), `packs/01`–`06` | PQC on Meshtastic, airtime, prior art, design options, micro-channel test plan |
| [packs/split/SUMMARY.md](packs/split/SUMMARY.md), `packs/split/S1`–`S7` | split-path authentication: TESLA anchors, time sync, erasure-coded signatures, assembly fields, ham legality, receivers, verification of V0 |
| [research/OPCODES-V0.md](research/OPCODES-V0.md) | the ASCII opcode language and its 5-bit brownout tier |
| `sim/` | host simulator and tests (`sim/tests/`) |
| [SIM-V0-REPORT.md](SIM-V0-REPORT.md) | simulator results (generated by `python -m sim.report`) |
| `tools/` | airtime and split-path calculators |
| [BENCH-READY-2026-12-06.md](BENCH-READY-2026-12-06.md), [TEST-BACKLOG.md](TEST-BACKLOG.md) | bench kit and the measurements to run |
| `packets/`, `PACKET-*.md`, `*-REPORT.md` | the work orders each step was done from, and their reports |

"(inference)" in the research marks reasoning rather than a sourced fact; every pack ends with "Weak evidence".

## Limits

- **Research preview.** Not externally audited, not for production, no stability promise.
- **Simulation only.** Channel, loss and timing are models; real LoRa fading, brownout behaviour and flash fit on the
  nRF52840 are open until the bench measurements are done.
- **Not certified.** Algorithm alignment with CNSA 2.0 only; nothing here is NSA-approved or validated.
- **Ham path:** the amateur-radio path is a personal experiment only; encryption is not allowed in amateur mode, the
  rules do not clearly allow the signature stream, and the product path is license-free (US Part 15, 902–928 MHz).
- Test transactions (T1) are testnet only; never real funds.

## Post-Quantum family

Projects with one goal: nothing you care about crosses a network under a key exchange or signature that a future
quantum computer can break.

| | **Post-Quantum Meshtastic** (this repository) | **[Post-Quantum Boxcar](https://github.com/SAMLLC-PROD/post-quantum-boxcar)** | **[Post-Quantum VPN](https://github.com/SAMLLC-PROD/post-quantum-vpn)** |
|---|---|---|---|
| Protects | packets on a low-rate LoRa mesh (authenticity) | **one service** (one connection) at a time | a **whole device or network path** |
| Where post-quantum lives | ML-DSA-87 epoch anchors + per-packet HMAC (TESLA), P-384 + ML-KEM-1024 key establishment | application-level TLS 1.3, in a sidecar next to an unmodified app | the VPN key exchange: IPsec IKEv2, or OpenVPN TLS 1.3 on Windows |
| Stage | research + simulator | preview | preview |

## Contributing, security, licence

- Most wanted: bench measurements, firmware work, and review of the time bound. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Vulnerabilities in the design or the simulator: do not open a public issue.** Use GitHub private vulnerability
  reporting; see [SECURITY.md](SECURITY.md).
- [Code of conduct](CODE_OF_CONDUCT.md).
- Licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Space Automation Machines LLC. See [NOTICE](NOTICE).
