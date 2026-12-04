# CAIN-42 — TRINITY AUDIT (new bundles)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Clean-copy PROOFLOOP audit of the new sealed bundles: each bundle's own verifier
runs from a fresh directory inside `bwrap --unshare-all`, and the network probe
must return `NET_BLOCKED`.

| Bundle | Verifier | Exit | Network |
|---|---|---:|---|
| `human-eval-opus-4-6-2026-12-04` | `verify_bench_offline.py` | 0 | `NET_BLOCKED` |
| `human-eval-sonnet-4-6-2026-12-04` | `verify_bench_offline.py` | 0 | `NET_BLOCKED` |
| `human-eval-haiku-4-5-2026-12-04` | `verify_bench_offline.py` | 0 | `NET_BLOCKED` |
| `human-eval-smollm2-135m-2026-12-04` | `verify_bench_offline.py` | 0 | `NET_BLOCKED` |
| `rtr4-capacity-scaling-2026-12-04` | `verify_rtr4_offline.py` | 0 | `NET_BLOCKED` |
| `rtr2-capacity-ceiling-2026-12-04` | `verify_rtr2_offline.py` | 0 | `NET_BLOCKED` |
| `name-docket-2026-12-04` | `verify_docket_offline.py` | 0 | `NET_BLOCKED` |
| `name-evidence-2-2026-12-04` | `verify_name_offline.py` | 0 | `NET_BLOCKED` |
| `arc-cycle1-2026-12-04` | `verify_arc1_offline.py` | 0 | `NET_BLOCKED` |

FALSEWORK: **REAL**, 0 findings.
KEYSTONE: **True**.

This is an integrity audit, not a new capability claim.
