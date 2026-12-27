# 3D Lieb–Thirring ($d=3, \gamma=1$) — Essential Results & Verification Code

Self-contained bundle of the preprint, exact certificates, proof notes, adversarial tests, and verified refutations. **No orchestration harness code is included.**

Read the full preprint first: **[`PREPRINT.pdf`](PREPRINT.pdf)** (LaTeX source: [`PREPRINT.tex`](PREPRINT.tex), Markdown: [`PREPRINT.md`](PREPRINT.md)).

## Contents

- `PREPRINT.pdf` / `PREPRINT.tex` / `PREPRINT.md` — complete 5-page preprint (clearly distinguishing **PROVED**, **VERIFIED (conditional)**, **CONJECTURED**, and **REFUTED**).
- `certs/`
  - `CERT_L_REPORT.md` — referee report for `CERT L` (`R_{1,3} <= [1.129555092735764365045 +/- 4.93e-22]`, conditional on Uyar Dec 12, 2026).
  - `verify_certL_standalone.py` — standalone zero-float `Fraction` + `flint.arb` replay of all 6 certificate layers.
  - `prover1_certL_arb.json`, `prover1_certG_full_arb.json`, `prover1_nash_L100_arb.json`, `prover1_nash_L100_den96_arb.json`, `prover1_RX_L_best.npz`, `uyar_verify_r3.py` — exact witnesses loaded by the verifier.
- `v2_creative/`
  - `UNCONDITIONAL_11517_PROOF.md` — complete 5-line unconditional proof of Theorem (B1) + Route A/B audit.
  - `CALLBACK_FINDINGS_CB18.md` — sharp `c_B* = 1/18` discovery, `eq. (3.9)` IBP reduction, and 5th-KdV refutation.
  - `verify_unconditional_lt3d.py` — `flint.arb` (`dps=80`) + `sympy` verification of Theorem (B1) and Route B bounds.
  - `test_cB_18_adversarial.py` — 50+ adversarial scalar/Bloch/matrix/Nelder–Mead tests for `c_B* = 1/18`.
  - `technique_cards_v2.json` — structured cross-subfield technique cards and objections.

## Requirements

Python `>= 3.11`, `python-flint`, `sympy`, `mpmath`, `numpy`, `scipy`.

## Verify

```bash
python certs/verify_certL_standalone.py
python v2_creative/verify_unconditional_lt3d.py
python v2_creative/test_cB_18_adversarial.py
```
