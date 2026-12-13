# Research packet: split-path post-quantum authentication (Meshtastic data + ham-band signatures) V0

cwd: the repo root. Docs and small calculators only (Python in tools/, like tools/airtime.py). Web search allowed; every
claim with URL and access date. Commit on master. Do not push. No transmitting, no firmware.

## The owner's idea (2026-12-05), to study, not assume
- Data rides Meshtastic (license-free 915 MHz, encrypted, CNSA 2.0: P-384 + ML-KEM-1024, AES-256, SHA-384).
- The heavy post-quantum signatures (ML-DSA-87, 4,627 B) ride a separate ham-band path in the clear (a signature does not
  obscure meaning), with more power/range. Clocks are synced (GPS) across the ham transmitter and the mesh radios.
- A receiver takes both paths, decodes the ham stream, and re-joins signatures and data into one path.
- BEMA's role: a resilient ASSEMBLY instruction: a small, heavily protected micro channel in each mesh packet (epoch,
  hash prefix, chain index) plus erasure-coded signature pieces, so either path can degrade and the join still holds.

## Packs (`packs/split/`)
1. `S1-tesla-and-anchors.md`: TESLA and its variants (mu-TESLA, TESLA++, inf-TESLA), Guy Fawkes, hash-chain broadcast
   authentication; using one ML-DSA-87 signature over a hash-chain anchor per epoch with per-packet MACs (HMAC-SHA-384 or
   truncated) under delayed key disclosure; security conditions (loose time sync bound, disclosure delay, replay); what
   CNSA 2.0 does and does not say about MAC truncation and hash chains. Prior PQ uses of TESLA-style schemes.
2. `S2-time-sync.md`: the time-sync accuracy TESLA needs at Meshtastic airtimes (use packs/03 numbers and tools/airtime.py),
   GPS on the candidate boards, holdover without GPS, and attacks on time (GPS spoofing) and their defences.
3. `S3-erasure-coded-signatures.md`: fountain/Raptor/RLNC/Reed-Solomon erasure codes for delivering a 4,627 B signature
   in pieces; overhead vs loss; how many pieces at 70/80/90% piece success; how pieces are bound (hash commitments).
4. `S4-assembly-micro-channel.md`: the assembly bits per mesh packet: what fields, how many bits, how protected
   (repetition, short BCH, CRC), cost per packet against the ~228 B payload, and how the receiver joins the paths;
   failure modes when one path is down. This is the BEMA tie-in; cite the BEMA reports read-only
   (BEMA detection study Phase 1 and Phase 2 reports, internal prior work, unpublished).
5. `S5-ham-legality.md`: 47 CFR Part 97 on the 33 cm band (902-928 MHz) and others: 97.113(a)(4) encoding to obscure
   meaning, whether signatures/authentication are allowed (FCC rulings, ARRL guidance, the 2023-2024 Part 97 changes),
   one-way transmissions, beacons/telemetry (97.203, 97.119 ID), automatic control, third-party traffic, commercial
   use, and whether signatures that authenticate traffic sent elsewhere (encrypted, Part 15) are allowed. Receive-only
   needs no license; transmitting needs a licensee (Technician covers 33 cm). Facts and open questions only.
6. `S6-receiver-and-alternatives.md`: receiver chain (SDR or ham radio + TNC/modem, a Pi, mesh node), candidate ham
   modes on 33 cm and their rates; and the alternative with NO ham path (signatures on a second license-free channel or
   pre-placed at pairing) so the design does not depend on a licence.
7. `S7-verify-v0.md`: Meshtastic V0 was written about half by a smaller model. Re-check, against primary sources, every
   fact of packs/SUMMARY.md that this packet relies on (frame size, fragment count, airtimes, crypto today, sizes); list
   each as CONFIRMED or CORRECTED with the source.
8. `packs/split/SUMMARY.md`: ten facts, the recommended design (or why not), the open questions for the owner, and what to
   prototype first with the three-board buy list.
