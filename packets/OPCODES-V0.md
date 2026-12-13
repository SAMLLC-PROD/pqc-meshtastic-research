# OPCODES-V0: an ASCII opcode language for the mesh, and its 5-bit brownout tier for the micro channel (owner, 2026-12-10)

The owner's idea: "ascii as a simple assembly language for the meshtastic ... each character or pair means something to code
or decode", and it is what populates the micro channel. Design (maintainer, agreed by the owner): ONE vocabulary, two tiers.

## Build (spec + code + tests; no firmware)
1. **Spec** `research/OPCODES-V0.md`:
   - Normal tier: printable ASCII. 1-char core opcodes; 2-char opcodes = Uppercase category + lowercase action (676);
     operands: decimal digits for small ints, base-85 (RFC 1924 alphabet, or Z85 — pick one, justify) for binary
     (tags, selectors, piece indexes); separators; batching several instructions in one ~200-char text message;
     an explicit end/checksum rule.
   - Categories: link control (ACK, NAK, retry, repeat-last, channel/preset switch, quiet), queries (battery, position,
     temp, rssi/snr, uptime, node list), commands (relay on/off, set mode/interval, reboot), reports (sensor, alarm,
     door, motion), emergency/roll-call (SOS, all-OK, check-in, moving), PQ housekeeping (request anchor piece N,
     key disclosure due/pointer, epoch, time-sync nonce request/reply).
   - Authentication: which opcodes ACT (need the 24 B TESLA tag from S1, carried base-85) vs request/report (no tag).
     The receiver is a lookup table: no opcode ever executes arbitrary content.
   - **Brownout tier** (the micro channel, pack 06 / S4): a reserved set of <= 32 opcodes, same names, sent as 5-bit
     numbers; each protected with Golay(24,12) (two opcodes per codeword) and repeated across packets; ONLY
     requests/status, never actions (no room for tags). Mapping table 5-bit <-> ASCII name.
   - Ham note: published table, so not "codes to obscure meaning" (47 CFR 97.113(a)(4)); cite.
   - Efficiency: bits per char vs raw binary on a private portnum; when to choose each.
2. **Code** `sim/opcodes.py`: encode/decode both tiers, base-85, Golay(24,12) encoder/decoder (corrects 3 bits),
   tag attach/verify via the existing sim TESLA classes.
3. **Tests** `sim/tests/test_opcodes.py`: round trips, every opcode unique, brownout set <= 32 and request/status only,
   acting opcodes rejected without a valid tag, forged/replayed tagged command rejected, Golay corrects <= 3 bit errors.
4. **Experiment** in sim/experiments.py + report section: brownout delivery of a 5-bit opcode vs per-packet loss and
   repetition count (independent and bursty loss), compared with sending the same intent as normal-tier ASCII.
5. Update README "Status" and add the spec to the start-here list. Run all tests. Commit to your builder branch.
PQC check: nothing classical added; tags stay HMAC-SHA-384 truncated as in D3.
