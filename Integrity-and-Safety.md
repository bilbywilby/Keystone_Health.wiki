# Integrity and Safety

## Safety rules
- No real PHI/PII in shared files.
- No secrets/tokens/private keys.
- Integer cents for money (`*_cents`), no float money.
- JSON fixtures/resources are strict JSON (no BOM/comments/duplicate keys).

## Integrity controls
- `Health/fixtures/fixtures_manifest.json` records fixture SHA-256, byte length, record count.
- `MANIFEST.sha256` records hashes for key tracked artifacts.
- `test_manifest_and_leak_guard.py` checks required manifest entries/hashes, manifest grammar, no tracked bytecode, script shebang/strict mode, and obvious leak markers.
- `fixtures_manifest_tool.py` refuses symlinks/traversal, rejects duplicate keys/BOM, detects orphans, enforces sorted entries, detects duplicate fixture digests, and writes atomically.
- CI gate is read-only (no populate/--sync-orphans).

## Commands
```sh
python3 Health/src/fixtures_manifest_tool.py verify --json
sh scripts/verify_manifest_gate.sh
python3 -m unittest test_manifest_and_leak_guard -v
sh scripts/run_manifest_negative_tests.sh
sh scripts/verify_wiki.sh
```

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
