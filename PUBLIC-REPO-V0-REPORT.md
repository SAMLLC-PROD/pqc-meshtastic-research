# PUBLIC-REPO-V0 report

Packet: `PACKET-PUBLIC-REPO-V0.md`. Docs and front matter only; no simulator code changed. Nothing pushed and no GitHub
settings changed.

## 1. README

Rewritten for outsiders: front badges and a "Research preview" banner; a one-paragraph "what it is" (TESLA delayed-key
MACs anchored by one ML-DSA-87 signature per epoch, RS-coded anchor pieces, P-384 + ML-KEM-1024, the ASCII opcode
micro channel); a short "How it works" pointing to THEORY-OF-OPERATIONS.md; status (research + simulator, no radio
measurements, bench kit chosen); simulator quick start; repo map; limits (not audited, not for production, simulation
only, not certified, ham path a personal experiment only); a "Post-Quantum family" section linking Boxcar and the VPN.
Every number in it comes from the packs, the decisions or SIM-V0-REPORT.md.

## 2. Front matter

- `LICENSE`: Apache-2.0, the same text as Boxcar's.
- `NOTICE`: Copyright 2026 Space Automation Machines LLC; third-party Python dependencies; a non-affiliation line for
  Meshtastic.
- `SECURITY.md`: GitHub private vulnerability reporting; scope written for a design + simulator (forgery, clock
  attacks, anchor-piece denial, errors in the packs).
- `CONTRIBUTING.md`: bench measurements, firmware, review of the time bound, pack corrections; ground rules (sources
  or "(inference)", decisions not changed in PRs, license-free only, testnet only, no secrets).
- `CODE_OF_CONDUCT.md`: Boxcar's file, verbatim (Contributor Covenant 2.1, reports through private reporting). It
  keeps Boxcar's "A dedicated contact address will be added before 1.0"; this repo has no 1.0, so the maintainer may
  want to reword that line.

## 3. Hygiene

- `.gitignore`: `.venv/`, `__pycache__/`, `.pytest_cache/` were already there; `*.pyc` added. No caches were tracked.
- Personal names: owner-named rulings and attributions replaced by "design decision" / "the owner" / "the maintainer"
  in DECISIONS.md (title now "Design decisions (D1–D7)"), TEST-BACKLOG.md, BENCH-READY, packs/SUMMARY.md,
  packs/05, packs/split/SUMMARY.md, S1, S7, research/OPCODES-V0.md, packets/*.md and the PUBLIC-REPO packet itself.
  Decision contents and dates are unchanged. "Guy Fawkes protocol" (a published protocol) is kept.
- Private paths and repos: home-directory paths, branch names, a commit hash and private file names for the BEMA
  detection study, the micro-channel review and the CCSDS detection research were removed from packs/06, S4,
  packs/split/SUMMARY.md, BENCH-READY and two packets. The findings and quotes are kept and cited as
  "internal prior work, unpublished" (Phase 1 / Phase 2 report, section names).
- Checks after the edits: no tracked file names a person other than the copyright holder, and none has a home path, an
  e-mail address or key material (grep for private-key headers and token prefixes found nothing).

## 4. THEORY-OF-OPERATIONS.md: errors fixed (only these)

1. "Signing every packet is impossible on a 1 % duty-cycle radio": US Part 15 15.247 has no duty-cycle limit
   (packs/01 §5, S7 5.1). Now "a shared, slow channel (US Part 15 has no duty-cycle limit, but every node shares one
   channel)".
2. The normal-tier example `0:Qb Rb3700,81 A.49BA` had the CRC of the longer example in research/OPCODES-V0.md (which
   includes `Rp…`). `sim.opcodes.crc16` gives `3F87` for this text, so it now reads `0:Qb Rb3700,81 A.3F87`.
3. "A 1 s bound is enough" now adds what the simulator found (SIM-V0-REPORT.md §2): a LONG_FAST mesh nonce sync gives
   about 1.8 s at one hop and 30 s at three, so d is sized with δ ≈ 5 s or a 1-hop time source is used.

The rest was checked against the packs and the report (227 B fragments, 21 fragments / 44 s, 4,736 B anchor and
0.05 %, 33 B per packet, k = 22 and 33/40/49 pieces, ~100 s / ~30 s, 75 B key packets, 1 W + 6 dBi) and left as is.

## 5. Tests

`.venv/bin/python -m pytest sim/tests -q` (Python 3.12.3, numpy 2.5.5, pqcrypto 1.0.0 = real ML-DSA-87, pytest 9.2.0):
**72 passed, 0 failed, 0 skipped**, run in the foreground before and after the edits. `tools/airtime.py` and
`tools/split.py` run.

## 6. GITHUB-SETTINGS.md

Description (212 characters), 14 topics, and "enable private vulnerability reporting", for the maintainer to apply.

## 7. Before publishing (not done here)

- **Git history.** Earlier commit messages still carry the owner-named wording, and every earlier commit's author
  metadata carries a personal name and e-mail address. The working tree is clean, but making the repo public with
  this history publishes them. Options: squash to one initial commit for the public repo, or rewrite authors and
  messages (`git filter-repo`), or accept them. This needs the maintainer's decision.
- The commit target: the packet says "commit on main"; this repo's default branch is `master`, and this job commits on
  `builder/mesh-public-repo-v0` for review.
- The CODE_OF_CONDUCT "before 1.0" line (§2).
