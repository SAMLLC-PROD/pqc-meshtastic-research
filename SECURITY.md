# Security policy

Post-Quantum Meshtastic is a **research preview**: a design, research notes and a host simulator. It is not externally
audited, not for production, and there is no firmware yet. We still want every security report, and we treat them as
private until they are resolved.

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a vulnerability.**

Use GitHub's private vulnerability reporting: go to this repository's **Security** tab and choose
**Report a vulnerability**. Only the maintainers see the report.

Please include:

- the commit, and the document section or simulator file the issue is in;
- what an attacker can do (forge or replay a packet, push a receiver's clock, break anchor delivery, ...), and the
  steps, a simulator scenario or a proof of concept to show it;
- any assumption you think the design gets wrong (time bound, disclosure delay, tag length, erasure coding).

What to expect:

- an acknowledgement within 5 working days;
- an assessment and, for a confirmed issue, a fix to the design or the simulator, recorded in the repository;
- credit to you if you want it. Please give us a reasonable time before you publish; we will agree a date with you.

## In scope

Anything that breaks what the design says it does, for example: a packet or anchor accepted that the sender did not
authenticate; a clock attack (mesh time, GNSS jump or drag, sync replay or delay) that makes a receiver accept a tag
after its key could be public; a way to turn forged anchor pieces into anything worse than denial; an error in the
security arguments, sizes or parameters in the research packs; a simulator check that passes when it should fail.

Out of scope: weaknesses in Meshtastic firmware, LoRa, ML-DSA, ML-KEM or the `pqcrypto` package themselves (report
those upstream; tell us too if the design should respond), the simulator's ML-DSA stub (it is marked not secure and
used only when `pqcrypto` is missing), and the amateur-radio path (a personal experiment, not part of the design's
product path).

## Supported versions

Only the latest commit on the default branch. There are no releases.
