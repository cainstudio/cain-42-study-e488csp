# e488-csp1-cost-selection-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Cost-aware selection under the CSP protocol.

| | |
|---|---|
| OMEGA seal | OMEGA-000001513 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T03:40:34Z |
| Merkle root | `8cfc9c2cd5547551b9d99e061dd9cc4920c2d9bfbfa3b5ee04c7d2eb7e922077` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 8 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e488-csp1-cost-selection-2026-12-01/`.

## Contents

- `CSP1_PREREGISTRATION.json`
- `CSP1_RUN_REPORT.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SALTS_REVEALED.json`
- `verify_csp1_offline.py`
