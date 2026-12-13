# PUBLIC-REPO-V0: make pqc-meshtastic-research a proper public repo (like Post-Quantum Boxcar / VPN)

Owner, 2026-12-12: "it has no description of really what it is and the theory of operations. Let's make that a legit
public repo as well." The repo is PRIVATE today. References: https://github.com/SAMLLC-PROD/post-quantum-boxcar and
https://github.com/SAMLLC-PROD/post-quantum-vpn (front matter, tone, "Preview" stance, family section).

cwd: this repo, branch main. `THEORY-OF-OPERATIONS.md` (condensed) was just written by the maintainer: keep it, fix only errors.

## Do
1. README rewrite for outsiders: one-paragraph "what it is" (post-quantum authentication for Meshtastic LoRa using
   TESLA delayed-key MACs anchored by one ML-DSA-87 signature per epoch, RS-coded anchor pieces, plus the ASCII opcode
   micro channel), a short "how it works" pointing to THEORY-OF-OPERATIONS.md, status (research + simulator, no radio
   measurements, bench kit chosen), quick start for the simulator, repo map, "Research preview: not audited, not for
   production; ham path is a personal experiment only", and a "Post-Quantum family" section linking Boxcar and the VPN.
2. Front matter like Boxcar: LICENSE Apache-2.0, NOTICE (Copyright 2026 Space Automation Machines LLC), SECURITY.md
   (private vulnerability reporting), CONTRIBUTING.md (how to help: bench measurements, firmware, review of the time
   bound), CODE_OF_CONDUCT.md (same as Boxcar's).
3. Hygiene: .gitignore (`__pycache__`, `.venv`, `*.pyc`); remove tracked caches if any; neutralize internal wording for
   the public (owner-named rulings -> "design decisions (D1–D7)", remove home-directory paths and references to private repos
   such as the BEMA detection study: keep the finding, cite it as internal prior work); no personal names beyond the
   copyright line, no home addresses, no secrets.
4. Make sure `python -m pytest sim/tests -q` passes; report counts.
5. Write `GITHUB-SETTINGS.md` with the description and topics to set (the maintainer applies them).

## Don't
- Don't push or change GitHub settings (the maintainer does). Don't delete research content; don't change the decisions.
- No new claims beyond the research; keep "(inference)" / "Weak evidence" markers.

## Land
Report `PUBLIC-REPO-V0-REPORT.md`. Commit on main. Write the landing.
