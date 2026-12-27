# AGENTS.md — Operational Guide for Autonomous Mathematical Research Campaigns

Concise, reusable rules and architecture invariants for coding and research agents running persistent, quota-aware, multi-session mathematical research campaigns.

## Core Principle

*The agents are replaceable. The research is not.*
All essential mathematical state, claims, proofs, certificates, and dead ends live in persistent storage (SQLite / immutable artifacts / version-controlled results) — never solely inside an agent chat session.

## Hard Safety & Integrity Rules

1. **Zero secrets in repo or state.** Never commit, log, hardcode, or persist API keys, tokens, cookies, or `.env` / `.mcp.json` contents in code, SQLite, manifests, or prompts. Reference credential aliases only.
2. **Never fake verification.**
   - Do not promote unverified LLM assertions to `FORMALLY_VERIFIED` or `HUMAN_ACCEPTED`.
   - Floating-point (`FP32`/`FP64`) screening is never mathematical proof; re-verify sharp constants and counterexamples with exact arithmetic (`fractions.Fraction`, `sympy`, `z3`) or rigorous interval/ball arithmetic (`flint.arb`, `mpmath.iv`).
   - Require isolated final kernel verification (`lake env lean` plus `#print axioms`, rejecting `sorry`, `admit`, `unsafe`, and unauthorized axioms) before promoting a Lean formalization to `FORMALLY_VERIFIED`.
3. **Lineage-wide reviewer independence.** An originating session (`claims.originating_session`) — and any session in its transitive artifact lineage — must never act as its own `reviewer_session`.
4. **Preserve failure distinctions.** Always classify failures accurately (`mathematical`, `formalization`, `infrastructure`, `review`, `policy_gate`). Never record a crash, timeout, rate limit, or formalization error as a mathematical disproof.
5. **Preserve target statements.** Never weaken or alter quantifiers or hypotheses during formalization. Any modified conjecture becomes a new candidate with explicit provenance.
6. **Report negative results honestly.** Record refuted lemmas, failing bounds, and counterexamples as structured `OBJECTION` / scoped `dead_ends` artifacts so future sessions do not repeat them.

## Orchestration & Anti-Grind Conventions

- **Hierarchical delegation:** Use the strongest available model with full tooling (code execution, literature search, independent verification) as the **orchestrator**, coordinating a small cap of frontier subagents (e.g., 1–2) while delegating bounded extraction, screening, and sanity checks to persistent, session-bound lower-tier worker threads.
- **Persistent sessions over ephemeral churn:** Reuse one workspace, one DB session row, and one compact memory file per worker thread rather than spinning up cold prompts every round.
- **Deterministic controller:** Put scheduling, leases/fencing tokens, retries, cooldowns, resource admission limits, and state transitions in code — not in prompts.
- **Three-layer literature & Technique Cards:** Store deep prior-art outputs as structured records (`source_records.jsonl`), archived prose (`full_reports/`), and a compact index (`literature_index.json`). Keep raw prose strictly after any prompt cache boundary. Distill transferable papers into structured `TECHNIQUE_CARD` artifacts (`mechanism_name`, `structural_trigger`, `concrete_transformation`, `fragile_hypothesis`, `target_mapping`, `mathlib_ids`, `source_provenance`).
- **Creativity & grind prevention:** Cap consecutive stagnant attempts on the same proof skeleton at 2–3. When stalled, apply a representation-shift operator (`DUALIZE`, `DEFORM_OR_STRENGTHEN`, `REVERSE_ENGINEER_EXTREMIZER`, or `INVERT_OBSTRUCTION`) and pull methods from adjacent subfields.
- **Byte-stable prefix ordering:** Assemble prompts in order: (1) stable instructions & frozen problem spec, (2) canonically serialized role-scoped tool manifest, (3) compact literature index, (4) append-only verified-lemma index, then cache boundary, then dynamic task delta and scoped `dead_ends`.

## Verification & Compute Safety

- **Single verification authority:** Use one authoritative claim state machine (`PROPOSED -> EVIDENCE_COLLECTED -> UNDER_REVIEW -> REVIEW_ACCEPTED -> FORMALIZATION_PENDING -> FORMALLY_VERIFIED -> HUMAN_ACCEPTED` or `REJECTED`).
- **Prevent BLAS oversubscription:** Set `OPENBLAS_NUM_THREADS=1`, `OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`, and `NUMBA_NUM_THREADS=1` prior to importing NumPy in light/parallel CPU workers.
- **Process cleanup:** Run untrusted/long-running subprocess trees inside OS-level kill-on-close containment with explicit timeouts.
- **Database discipline:** Enforce `PRAGMA foreign_keys = ON`, WAL mode, atomic writes, and versioned idempotent schema migrations. Never run LLM or subprocess calls inside a DB transaction.
- **Proof & computation caches:** Key proof caches by normalized statement, assumptions, toolchain version, Mathlib revision, import fingerprint, and policy version; fail closed on any mismatch or corruption. Never cache timeouts or infrastructure errors as negative mathematical results.

## Recommended Repository Structure (Per Problem Branch)

Keep the orchestration harness private/local if desired, and publish each problem on its own clean branch containing only:

```text
results/
  PREPRINT.pdf        # Compiled self-contained preprint
  PREPRINT.tex        # LaTeX source (portable standard packages)
  PREPRINT.md         # Readable Markdown preprint
  README.md           # Exact reproduction commands & dependencies
  certs/              # Exact Fraction/Arb/Lean verification scripts & witnesses
  v2_creative/        # Key proof notes, adversarial tests, technique cards & refutations
```
