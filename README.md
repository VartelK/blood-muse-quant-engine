# Quant Engine — Blood spike (side repo)

Experimental Blood port of the momentum ranking core from the Python
quant engine (`../quant-engine`). This is a **side repo**: it does not
replace or disturb the Python app, holds no account connection, no network
code, no keys and no orders.

Blood (Anomaly, the company behind OpenCode) is early pre-alpha with no
backward compatibility before 1.0, and its cryptography/TLS are unaudited
and not for production — so nothing account- or trading-related belongs
here yet. This spike only evaluates the language on isolated math:
30/90-day vol-normalised momentum ranking, long top quintile / short
bottom, inverse-vol capped weights, flat below 10 eligible markets.

## Run

Requires Blood 0.0.30 (pinned; expect breaking changes in later releases)
and Clang 16+.

```bash
export PATH="$HOME/.blood/bin:$PATH"
blood test
blood run
```

Verified 2026-12-29 with Blood 0.0.25, re-verified 2026-12-30 with
Blood 0.0.27, 2027-01-01 with Blood 0.0.28 and 2027-01-02 with Blood
0.0.30 (pin upgraded after testing each time; 0.0.30 still warns its
crypto/TLS are unaudited): 3/3 tests
pass, `blood check`
and `blood lint` clean, demo prints 4 long / 4 short / gross 0.8, matching
the Python implementation's counts, gross exposure and per-market cap on
the same synthetic history.
