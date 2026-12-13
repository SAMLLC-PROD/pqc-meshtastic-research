# Research packet: post-quantum Meshtastic, and a packet-layer micro channel (V0)

cwd: the repo root. Docs only. Web search allowed; every claim with URL and access date (YYYY-MM-DD); each pack ends with
"Weak evidence". No firmware written in this packet. Commit on master. Do not push.

## Frame (owner, 2026-12-05)
- Meshtastic on LoRa (915 MHz US ISM, license-free settings only; encryption is not allowed in amateur mode, so this
  work stays on the license-free settings). We own both ends: open firmware, our own nodes.
- Two goals: (A) CNSA 2.0 on Meshtastic: P-384 + ML-KEM-1024 hybrid key establishment, ML-DSA-87 signatures,
  AES-256, SHA-384 (the owner's CNSA 2.0 ruling, 2026-12-04); never propose ML-KEM-768 or X25519-only as the target.
  (B) A cooperative micro channel at the packet layer: a few priority control bits carried with extra redundancy in
  every packet, and how they survive as the link degrades. This also feeds the BEMA line's open question (how often a
  degraded link keeps sync / how small bits survive); BEMA work continues separately (gate G0 running).
- Background, readable (internal prior work, unpublished): the BEMA detection study (Phase 1 and Phase 2 reports), the micro-channel
  review (its cliff notes and verdict), and the CCSDS detection research (its summary). Read them; do not edit them.

## Packs (`packs/`)
1. `01-meshtastic-today.md`: Meshtastic's current crypto (channel PSK AES-CTR, PKI direct messages with X25519 since
   2.5, any signing), packet format and maximum payload, routing/flooding and hop limits, modem presets with real
   bit rates and airtime, duty-cycle and airtime rules (US FCC Part 15.247; EU 868 for contrast), firmware structure
   (where crypto and packet handling live), and open security issues or audits.
2. `02-pqc-sizes-and-cost.md`: ML-KEM-1024, ML-DSA-87 (and SLH-DSA/LMS as notes only) sizes; published speed, RAM
   and flash on Cortex-M4 (pqm4), ESP32/ESP32-S3, nRF52840; what fits on Meshtastic boards.
3. `03-airtime-math.md`: bytes and airtime for one CNSA 2.0 key establishment and one signature at each preset
   (fragments of the max payload, per hop), loss and retry effects, duty-cycle limits. Tables, with formulas cited.
4. `04-prior-art.md`: PQC on LoRa/LoRaWAN/low-power mesh, constrained-network PQC (IETF lake/ace/cose PQ drafts,
   EDHOC with PQ, KEM-TLS ideas, pre-shared key distribution, signature avoidance with KEM-based auth), any
   Meshtastic PQC issue or fork.
5. `05-design-options.md`: options only, with pros/cons and cost from packs 1-4: session-once hybrid KEM with
   fragmentation, out-of-band/pre-placed public keys (QR at pairing), KEM-based authentication to avoid ML-DSA on
   air, relay-node key caching, symmetric ratchet after one PQ exchange. Downgrade rules (CNSA only, no classical
   fallback once paired).
6. `06-micro-channel-test.md`: a packet-layer micro channel test plan on stock firmware: what bits, what redundancy,
   what we measure (bit survival vs SNR/RSSI, packet loss, hops), the test set-up with three nodes, and what result
   would tell the BEMA/micro-channel line something new.
7. `SUMMARY.md`: ten facts with sources, and a buy list (three boards, which, why, price, links).

## Outputs
- The packs above and `packs/SUMMARY.md`. Land with one line: Done: or Blocked: and the top design option.
