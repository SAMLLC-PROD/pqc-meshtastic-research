# Contributing to Post-Quantum Meshtastic

Thanks for looking. This is a **research preview**: paper research, design decisions D1–D7 and a host simulator. The
most useful contributions right now are:

- **bench measurements** on real radios: the four in [BENCH-READY-2026-12-06.md](BENCH-READY-2026-12-06.md) (over-the-air
  PQ numbers on 500 kHz presets, the width of the "sync held, payload lost" brownout band, nRF52840 flash fit, the T1
  testnet demo in [TEST-BACKLOG.md](TEST-BACKLOG.md)). Report the boards, firmware version, preset, attenuation steps,
  and receiver-measured SNR/RSSI with the raw logs;
- **firmware**: TESLA tags and key disclosure, RS anchor pieces and the opcode micro channel on Meshtastic
  (ESP32-S3 and nRF52840 first), on a private portnum, license-free settings only;
- **review of the time bound**: the security of TESLA here rests on the receiver's clock bound and the disclosure delay
  (packs/split S1, S2; [SIM-V0-REPORT.md](SIM-V0-REPORT.md) §2 lists two gaps the simulator found). Attacks, better
  sync schemes, or a proof that the bound holds are all welcome;
- corrections to the research packs: a wrong number, a broken or outdated source.

Security issues go through private reporting, never a public issue: see [SECURITY.md](SECURITY.md).

## Ground rules

- **Sources or "(inference)".** Every factual claim in the research cites a source with its access date; reasoning is
  marked "(inference)"; each pack keeps its "Weak evidence" section. Do not remove those markers.
- **Decisions stay recorded.** A change to D1–D7 is proposed in an issue, not made in a pull request.
- **License-free only for the product path.** Measurements and firmware use US Part 15 settings (902–928 MHz). The
  amateur-radio path is a personal experiment, never product infrastructure; no encryption in amateur mode.
- **Testnet only** for transaction tests; never real funds, never a mainnet key on a test node.
- **No secrets.** Never commit a private key, channel PSK or real node identity; tests generate keys at run time.

## Running the tests

```sh
python3 -m venv .venv && .venv/bin/pip install -r sim/requirements.txt
.venv/bin/python -m pytest sim/tests -q
```

If a change alters simulator results, regenerate the report with `.venv/bin/python -m sim.report` in the same pull
request.

## Pull requests

- One topic per pull request, with tests for new simulator behaviour.
- By contributing you agree that your contribution is licensed under the Apache License 2.0, the project's licence
  (section 5 of the licence).
- Follow the [code of conduct](CODE_OF_CONDUCT.md).
