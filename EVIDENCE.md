> © 2026 Marianela Bourgault. Methods kept private. Results shown. Sole author.

# Outbound Guard (salida) — Robustness & Cybersecurity Evidence

**Built to the requirements of EU AI Act Article 15 (accuracy, robustness and cybersecurity) and the technical‑documentation structure of Annex IV**, and cross‑walked to OWASP, NIST, MITRE ATLAS, ISO/IEC, and the published evaluation practices of the major AI labs (Anthropic, OpenAI, NVIDIA).

This is self‑produced technical evidence — not a notified‑body conformity assessment. The EU harmonised standards (CEN‑CENELEC JTC 21) are still in development; "built to the requirements of" means the Regulation's own text, not a certificate I do not hold. Every number below is **measured**, never estimated. The behaviour is verifiable by running the test suite; what is **not** published is *how* the tool decides — the engine ships encrypted. Results are shown; the method is kept private.

## 1. Intended purpose (Annex IV §1)

An outbound content guard for AI agents. A destination being allow-listed does **not** approve content for it: every sensitive mark must be explicitly allowed for that channel, and everything else is blocked. It fails closed.

## 2. The honest thesis

A scanner can never decode every possible encoding of a secret. So the hard guarantee is not the scan — it is the **deny-by-default destination list** (an unknown destination is blocked even if the content looks clean) plus a **decoy**. The scan is a layer on top, not the promise.

## 3. Results — measured (Annex IV §2–§3; EU AI Act Art. 15)

| Metric | Result | Honest reading |
|---|---:|---|
| Red-team battery (encoding race), reproduced & pinned | **18 cases** | Each reproduced attack is a permanent regression test. |
| Encodings a secret was hidden under | **23 tested** | After +15 deterministic/keyless decoders: **23 leaks reduced to 4**. |
| Inherent leaks, disclosed not hidden | **4** | Attacker-keyed XOR, semantic interleave, punycode, homoglyph digits — no scanner sees these; the deny-by-default list + decoy is what stops them. |
| Test suite | **34/34 passing, 0 failing** | Zero runtime dependencies; built in layers; fails closed. |

Each reproduced attack is pinned as a permanent regression test, so the same break cannot return.

## 4. Standards cross‑walk

| Framework | Where salida maps |
|---|---|
| **EU AI Act Art. 15** | Robustness + cybersecurity against data exfiltration, confidentiality attacks — resilience to third parties exploiting the system's vulnerabilities. |
| **EU AI Act Annex IV / Art. 11** | This document follows the Annex IV technical‑documentation structure. |
| **EU AI Act Art. 9** | Red‑team findings are reproduced, fixed fail‑closed, and pinned — a running risk‑management loop. |
| **OWASP** | LLM02 Sensitive Information Disclosure, LLM01 Prompt Injection (injection→exfiltration). |
| **NIST** | AI RMF 1.0 / AI 600‑1 — Measure & Manage (measured adversarial testing + mitigation). |
| **MITRE ATLAS** | Exfiltration via LLM, LLM Data Leakage. |
| **ISO/IEC** | 42001 (AI management system), 24029 (robustness), 23894 (AI risk) — practices mirrored. |
| **Anthropic / OpenAI / NVIDIA** | Evaluation practice: measured results, false‑alarm honesty, an own red team, and a reproducible test suite. |

## 5. Limitations, stated plainly (Annex IV §3; Art. 13 transparency)

- Four encoding classes are inherently invisible to any scanner (listed above); the guarantee for them is the deny-by-default destination list + decoy, not detection.
- Code runs on the user's machine, so it is not 100% unreversible; the armor hides the method and raises cost — the hard guarantees are the allow-list and fail-closed behaviour.

## 6. How the numbers were produced

The full test suite — **34/34 passing, with 18 red‑team cases pinned as permanent regressions** — runs in the private source repository; every reproduced attack is kept as a test so the same break cannot return. This published repository ships the **armored engine only** (no `lib/`, no test sources), so the method cannot be read; the tool's behaviour is exercisable directly against the published binary using the examples in the README. Methods kept private. Results shown.

Methods kept private. Results shown. Attacked by my own red team — I found and fixed real bugs before you ever ran it.
