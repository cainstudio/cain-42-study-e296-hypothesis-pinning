# e296-hypothesis-pinning-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000255 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T16:30:19Z |
| Merkle root | `b1e2e063c938ea35d32a0c39f0f22b6f40d2b78b16ae1591f34b9344a0636ebd` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **HYPOTHESIS_SPACE_PINNING_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e296-hypothesis-pinning-2026-11-25/`.

## Contents

- `E296_ACCEPTANCE_REGISTRY.json`
- `E296_EXTERNAL_REVIEW_STATUS.json`
- `E296_FINAL_REPORT.md`
- `E296_LIMITATIONS.md`
- `E296_MANIFEST.json`
- `E296_NEXT_PLAN.md`
- `E296_OMEGA_SEAL.json`
- `E296_PREREGISTRATION.json`
- `E296_PREREGISTRATION_FREEZE.json`
- `E296_PUBLIC_SUMMARY.md`
- `E296_RUN_REPORT.json`
- `E296_SALT_REVEALED.json`
- `E296_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e296_offline.py`
