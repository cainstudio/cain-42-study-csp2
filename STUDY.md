# csp2-protocol-replication-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The protocol gain replicates where discovery is hard and is harmless where it is easy.

| | |
|---|---|
| OMEGA seal | OMEGA-000001063 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T17:40:37Z |
| Merkle root | `d2355e728c28c946e9fa52b13a3ae0e5b42ae1695e2b9359cf15b7102e7a5481` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PROTOCOL_GAIN_REPLICATES** |
| Files | 12 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/csp2-protocol-replication-2026-11-30/`.

## Contents

- `CSP2_ENGINE_FREEZE.json`
- `CSP2_PREREGISTRATION.json`
- `CSP2_ROWS.json`
- `CSP2_RUN_REPORT.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SALTS.revealed.json`
- `TAMPER_RESULTS.json`
- `VERIFICATION_RESULTS.json`
- `verify_csp2_offline.py`
