# Rechecker

> A 15-agent chain-of-verification code review skill for Claude — with pre-flight lint/test grounding, adversarial red-team with working proof-of-concepts, and a fix-verifier that produces ready-to-apply patches.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skill Format](https://img.shields.io/badge/Claude-Skill-blueviolet)](https://docs.claude.com)

---

## What is this?

**Rechecker** is a [Claude Skill](https://docs.claude.com) that turns Claude from a single-pass reviewer into a disciplined 15-agent review chain. Each agent both adds a narrow specialist lens *and* explicitly verifies every finding produced by the agents before it.

The payoff: **breadth** (fifteen different lenses), **depth** (every claim is pressure-tested), **grounding** (real linter and test output, not guesses), and **actionability** (the report ships you working patches, not just opinions).

### Why "Rechecker"?

Because the core design pattern is that each agent re-checks the ones before it. You don't just get fifteen parallel opinions that agree with each other out of politeness — you get fifteen opinions that were forced to argue.

---

## Highlights

- **15 sequential agents** — Mapper, 11 specialists, Red-Team, Fix-Verifier, Synthesizer.
- **Chain-of-verification protocol** — every agent from #2 onward must `CONFIRM`, `REFUTE`, or `REFINE` every prior finding in its lens.
- **Pre-flight Ground Truth** — orchestrator runs linters, type checkers, tests, and dependency audits before the chain starts. Real output anchors the agents and cuts hallucinations hard.
- **Adversarial Red-Team (Agent 13)** — tries to build working proof-of-concepts for the highest-value findings. Successful PoCs get flagged `EXPLOITABLE` in the final report.
- **Fix-Verifier (Agent 14)** — writes minimal unified-diff patches for critical and exploited findings, verifies them against the red-team's PoCs, and flags them `FIX READY`.
- **Contested findings preserved** — when agents disagree, the synthesizer shows both sides rather than averaging them into mush.
- **Aggressive triggering** — designed to activate on any code review request, not just "deep" or "paranoid" ones.

---

## Architecture

![Rechecker architecture](docs/architecture.svg)

**Flow:**

```
Inputs + Ground Truth bundle
        ↓
 [1] Mapper → [2] Correctness → [3] Error Handling → [4] Security
        → [5] Concurrency → [6] Performance → [7] Data Integrity
        → [8] Dependencies → [9] Observability → [10] Tests
        → [11] API Design → [12] Readability
        → [13] Red-Team (builds PoCs)
        → [14] Fix-Verifier (writes patches)
        → [15] Synthesizer → Final report
```

Each agent receives the full accumulated chain so far — not just the previous agent's output. Verification is about the whole chain, not the most recent link.

---

## Installation

### Requirements

- **Claude.ai** (web, desktop, or mobile) with Skills enabled, **or**
- **Claude Code** CLI, **or**
- Any environment where you can add a custom skill to Claude's skill directory.

### Option 1: Install the packaged `.skill` file (recommended)

1. Download [`rechecker.skill`](./rechecker.skill) from this repo.
2. Upload it to Claude via the skills interface in your Claude product of choice.
3. Done. The skill will now trigger on code review requests.

### Option 2: Install the folder directly (for developers / tweakers)

Clone the repo and copy the `rechecker/` folder into your Claude skills directory:

```bash
git clone https://github.com/TixDK/rechecker.git
cd rechecker

# For Claude.ai skills, upload the folder via the UI
# For Claude Code, copy into your skills path:
cp -r rechecker ~/.claude/skills/
```

### Option 3: Build the `.skill` file yourself

If you've made changes and want to repackage:

```bash
# Requires Anthropic's skill-creator scripts
python -m scripts.package_skill ./rechecker ./dist
```

The output is a self-contained `.skill` zip you can share.

---

## Usage

Once installed, the skill triggers automatically. Just ask Claude to look at code:

- "Review this PR before I merge it."
- "Check my code for anything I might have missed."
- "Is this safe to ship?"
- "Audit this auth module."
- "Find bugs in this diff."
- "Look over my payment service."
- "What am I missing here?"

Claude will:

1. Ask brief clarifying questions if it needs context (what the code does, what you're worried about).
2. Run the pre-flight Ground Truth step — linters, type checkers, tests, dependency audits — if the tools are available.
3. Spawn the 15-agent chain sequentially.
4. Deliver a consolidated report saved to a markdown file in your working directory.

### When NOT to trigger

Rechecker is overkill for:

- "Is this typo check correct?"
- "Format this snippet."
- "What does this function do?"
- "Explain this code to me."

Those are single-pass concerns. The skill description deliberately avoids triggering on them.

---

## The 15 Agents — Deep Dive

### Agent 1 — Mapper
**Role:** Grounds every downstream agent in the same mental model of the code.

Produces a short opening doc: **overview** (what this code is, what larger system it lives in), **entry points** (functions/endpoints external callers use), **core flows** (one-line call traces for the main use cases), **assumed contract** (what the code assumes about its inputs, callers, and environment — most bugs live in the gap between assumption and reality), and **surface area to watch** (where downstream agents should look hardest).

No findings at this stage. The Mapper is a map-maker, not a judge.

### Agent 2 — Correctness
**Role:** Logic bugs.

Looks for code that does what the author wrote but not what they meant. Off-by-one errors, inverted conditions, incorrect operator precedence, loop-variable shadowing, mutable default arguments, type coercion surprises, incorrect use of `==` vs `is`, `and`/`or` short-circuit misuse, copy-paste bugs.

### Agent 3 — Error Handling
**Role:** What happens when things go wrong.

Exceptions that are caught and swallowed, error paths that aren't taken, bare `except` / `catch (Exception)` blocks, missing timeouts, missing retries, retries that make things worse, failures that leave the system in a half-state, assumptions that files exist, assumptions that the network is up, boundary conditions (empty, null, max int, negative, unicode, very long, very small).

### Agent 4 — Security
**Role:** Adversarial input validation and attack surface analysis.

Injection (SQL, shell, LDAP, template, CRLF, header), auth and authorization correctness (does the check verify *ownership*, not just login?), secrets hygiene (hardcoded, in logs, in URLs), input validation (length, type, whitelist, path traversal, SSRF), deserialization (`pickle`, unsafe YAML, `eval`), crypto pitfalls (MD5/SHA1 for integrity, ECB, static IVs, `==` instead of constant-time compare, `Math.random` for tokens), CSRF/CORS/clickjacking, info leaks (stack traces, timing attacks), trust boundaries.

### Agent 5 — Concurrency
**Role:** Races, shared state, resource leaks.

Data races on shared mutable state, TOCTOU bugs, unlocked reads of critical sections, deadlocks, lock-ordering inversions, resource leaks (file handles, DB connections, goroutines/threads), thread-unsafe libraries used from multiple threads, async/await misuse (missing `await`, fire-and-forget promises), queue-full / queue-empty edge cases, cancellation propagation.

### Agent 6 — Performance
**Role:** Pitfalls that bite at realistic input sizes.

Algorithmic problems (O(n²) where O(n) is easy), I/O patterns (N+1 queries, sync I/O in hot paths, missing batching), memory (unnecessary allocations in loops, retained references, string concatenation in tight loops), cache behavior, network chattiness. Skips micro-optimizations — those are info-level at most.

### Agent 7 — Data Integrity *(new in Rechecker)*
**Role:** How the code treats data at rest and in motion.

Transactions and atomicity (multi-step writes outside a transaction, partial-write observability), consistency boundaries (cache/DB ordering, cross-service writes with no compensation), schema drift (code vs DB mismatches, nullable drift), data types and precision (money as float, timestamps without timezone, integer width mismatches), uniqueness and keys, orphans and referential integrity, idempotency (retry-safe operations, webhook dedup), silent loss paths (`ON CONFLICT DO NOTHING` surprises, truncation on store, encoding round-trips).

### Agent 8 — Dependencies *(new in Rechecker)*
**Role:** Supply chain and third-party risk.

Unpinned versions, known CVEs, abandoned packages, typosquat risk, over-broad dependencies, transitive surprises, build-time code execution (`postinstall` scripts, unsafe `setup.py`), lockfile hygiene, registry integrity (Git URLs, `http://` sources), language/runtime version drift, license compatibility. Leans hard on `npm audit` / `pip-audit` / `cargo audit` output if available in the Ground Truth bundle.

### Agent 9 — Observability *(new in Rechecker)*
**Role:** Can the 3 AM on-call figure out why this is broken?

Logging gaps on error paths, over-logging, sensitive data in logs, missing correlation IDs, missing metrics on the critical surface, high-cardinality metric labels, missing alerting hooks, health-check correctness (`/health` that lies), configuration/feature flags (hardcoded values forcing redeploy), rollout and rollback posture, timeout/retry visibility, cost and quota telemetry.

### Agent 10 — Tests
**Role:** Will the tests catch the regression?

Missing coverage on risky paths surfaced by earlier agents, tautological assertions, mocked-until-meaningless tests, brittle tests (coupled to private methods), flaky patterns (sleeps instead of waits, timezone-dependent assertions), missing edge cases, imbalance (over-testing getters while complex logic is uncovered). Cross-references the Ground Truth test-run output — a test that's failing in pre-flight is a different problem than one that's missing.

### Agent 11 — API Design
**Role:** What will callers regret?

Function signatures that are easy to misuse, inconsistent naming, leaky abstractions, backward-incompatible changes that should have been deprecations, parameter order surprises, overloads that differ in subtle semantics, default values that change behavior in non-obvious ways, HTTP endpoints with inconsistent error shapes.

### Agent 12 — Readability
**Role:** What will someone reading this in six months with no context get stuck on?

Magic numbers, clever one-liners that hide intent, missing or misleading comments, function/class names that don't match what they do, dead code, commented-out code, inconsistent idioms, hidden state via globals or module-level side effects, implicit dependencies on import order.

### Agent 13 — Red-Team *(new in Rechecker)*
**Role:** Build working proof-of-concepts.

Picks the highest-leverage critical and high findings from the chain and attempts to construct concrete exploits. For each attempt:

- **Input-driven exploits:** exact payload + resulting query/command/markup
- **Auth/authz bypass:** exact request sequence with headers, cookies, body
- **Race / TOCTOU:** step-by-step interleaving transcript
- **Logic bombs:** input that drives the code into impossible branches, infinite loops, NaN/overflow
- **Data corruption:** sequences that leave the data store in an illegal state
- **DoS:** practical-sized inputs that blow up memory, CPU, or external quota
- **Supply chain:** minimal call pattern reaching a known-vulnerable dep

Each attempt is recorded with `Result: EXPLOITED | FAILED | INCONCLUSIVE`. A successful exploit elevates the original finding to `EXPLOITABLE` in the final report — the strongest signal the chain produces.

**Safety rules:** PoCs are illustrative only. No live attacks, no credential harvesting, no destructive execution. Everything is transcripts, payloads, and reasoning — never run.

### Agent 14 — Fix-Verifier *(new in Rechecker)*
**Role:** Turn findings into ready-to-apply patches.

For each qualifying finding (all criticals with local fixes, all `EXPLOITED` findings, all `high`-severity findings with a fix under ~30 lines of diff), produces a unified-diff patch plus verification notes:

- **Behavior preserved:** what non-buggy callers still see
- **Issue addressed:** how the patch closes the finding's root cause
- **Tests:** existing tests that should still pass, or new tests to add
- **Red-team re-run:** whether the PoC now fails against the patched code
- **Side effects:** callers, serialized data shapes, log lines that change
- **Confidence:** HIGH / MEDIUM / LOW with an explicit rubric
- **Residual risk:** what the patch doesn't fix

Patches verified at HIGH confidence get flagged `FIX READY` in the synthesizer's final report.

### Agent 15 — Synthesizer
**Role:** Produce the single report the human actually reads.

Consolidates duplicates, preserves dissents in a dedicated "Contested findings" section, prioritizes the top 3 things to fix first, attaches `EXPLOITABLE` and `FIX READY` flags to the relevant findings, and summarizes the Ground Truth pre-flight results. Never invents findings and never upgrades severity unilaterally — it's summarizing, not reviewing.

---

## Example Run (Sample Output)

Given a Python Flask endpoint that handles user profile updates, Rechecker might produce:

```markdown
# Code review — profile_api.py

## Executive summary
Two critical issues: a SQL injection in the profile search (with working PoC),
and an authorization check that verifies login but not ownership. One FIX READY
patch attached. Several high-severity error-handling gaps around DB timeouts.
Overall structure is sound.

## Top 3 things to fix first
1. **profile_api.py:47** — Parameterize the `search_query` in `search_profiles()`.
   PoC attached (F#3). FIX READY — see patch below.
2. **profile_api.py:112** — `update_profile()` checks auth but not that the
   authenticated user owns the target profile_id. Trivial horizontal privilege
   escalation. (F#7, EXPLOITABLE)
3. **profile_api.py:78** — DB timeout in `get_profile()` is re-raised as a
   generic 500; observability agent flagged lost signal. (F#14)

## Findings by severity

### Critical

[F#3] critical — SQL injection in search_profiles()   [EXPLOITABLE] [FIX READY]
  Location: profile_api.py:47
  Issue: f-string interpolation of `request.args.get("q")` into raw SQL.
  Why it matters: Unauthenticated data exfiltration of the users table.
  Evidence: red-team PoC succeeded with payload `' OR '1'='1`.
  Suggested fix: Use parameterized queries via SQLAlchemy text binding.
  Confirmed by: security, data integrity, red-team, fix-verifier

[F#7] critical — Missing ownership check in update_profile()   [EXPLOITABLE]
  Location: profile_api.py:112
  Issue: `@require_auth` decorator verifies session but not that session.user_id
         matches the `profile_id` path parameter.
  Why it matters: Any logged-in user can modify any other user's profile.
  Evidence: red-team PoC — authenticated as user A, issued PATCH to
            /profiles/<B>, saw 200 OK and B's data updated.
  Suggested fix: Add `if session.user_id != profile_id: abort(403)` or introduce
                 an ownership-checking decorator.
  Confirmed by: correctness, security, red-team

### High

[F#14] high — Generic 500 on DB timeout hides on-call signal
  ...

## Red-team results
- F#3: EXPLOITED — payload `' OR '1'='1` returned all rows
- F#7: EXPLOITED — horizontal privilege escalation confirmed
- F#22 (XSS in name field): FAILED — Flask's Jinja autoescape blocks it
- F#31 (DoS via large payload): INCONCLUSIVE — requires load test

## Ready-to-apply fixes
- F#3 (HIGH confidence): parameterized query in search_profiles()

```diff
- query = f"SELECT * FROM profiles WHERE name LIKE '%{q}%'"
- rows = db.execute(query).fetchall()
+ query = text("SELECT * FROM profiles WHERE name LIKE :pattern")
+ rows = db.execute(query, {"pattern": f"%{q}%"}).fetchall()
```

Red-team re-run: the `' OR '1'='1` payload now returns zero rows, matching
expected LIKE-string escape behavior.

## Contested findings
F#22 — XSS in name field:
  Security agent flagged it. Red-team attempted exploit, failed because Flask's
  autoescape is on and the template doesn't use `|safe`. Requires human
  judgment: is autoescape guaranteed elsewhere?

## Coverage notes
- Red-team produced 2 EXPLOITED PoCs, 1 FAILED attempt (real signal), 1 INCONCLUSIVE
- Dependencies lens produced no findings — no third-party code in this file
- Observability lens produced the most findings (6) — this module is noisy

## Ground Truth summary
- ruff: 3 warnings (non-blocking)
- mypy: clean
- pytest: 14 passed, 0 failed
- pip-audit: no vulnerable dependencies
```

The exact shape varies by codebase, but the structure is consistent: executive summary, top-3 priorities, severity-ranked findings, red-team results, ready-to-apply patches, contested findings, coverage notes, and the pre-flight ground truth.

---

## Timing

Rechecker targets **~7–10 minutes** end-to-end per review, vs. ~5 minutes for a shorter single-pass. The extra time buys the red-team PoCs and the ready-to-apply patches — the two outputs that most directly save you time downstream.

You can ask Claude for a faster pass ("skip the red-team, just the chain") and it will trim appropriately.

---

## Contributing

Contributions are welcome. The skill's power comes from the quality of the agent prompts, so prompt-level PRs are the highest-impact kind.

### Development workflow

```bash
git clone https://github.com/TixDK/rechecker.git
cd rechecker

# Edit agent prompts in rechecker/agents/*.md
# Edit top-level instructions in rechecker/SKILL.md

# Repackage when ready
python -m scripts.package_skill ./rechecker ./dist
```

### What makes a good PR

- **New specialist agent:** must have a narrow, orthogonal lens that doesn't overlap existing agents. Must follow the `_shared.md` protocol (verification → new findings → dissents).
- **Prompt improvement to an existing agent:** should include a before/after example showing an improvement (a finding the new prompt catches that the old one missed, or a hallucination the new prompt avoids).
- **New Ground Truth tool integration:** add it to the SKILL.md's Step 0 section with a one-liner on what it captures and how agents should use the output.
- **Bug fix:** reproduce the bug in an example review, then show the fix.

### What to avoid

- **Merging agent lenses.** The power of chain-of-verification comes from each agent being forced to commit to one lens. Don't combine Correctness and Error Handling because they "overlap" — they don't, and merging them reduces pressure.
- **Agent count creep without a clear specialty.** Adding a 16th agent is fine *if* it has a lens the other 15 don't. If it's "kind of like the security agent but broader," reject.
- **Softening the verification protocol.** CONFIRM/REFUTE/REFINE exists on purpose. "Generally agrees" is not a valid state.
- **Removing the red-team safety rules.** PoCs are illustrative, never executed. This is non-negotiable.

### Opening an issue

Good issues include:

- A concrete code snippet that Rechecker reviewed
- The output you got
- The output you expected
- Which agent(s) you think should have caught or not-caught the finding

### Code of conduct

Be kind. The point of this skill is to pressure-test code, not contributors.

---

## Evolution from ten-agent-code-review

Rechecker is a descendant of Anthropic's example `ten-agent-code-review` skill. The diff:

| Dimension                | ten-agent-code-review | Rechecker                                 |
|--------------------------|-----------------------|-------------------------------------------|
| Agent count              | 10                    | **15**                                    |
| New specialist lenses    | —                     | **Data Integrity, Dependencies, Observability** |
| Ground Truth pre-flight  | —                     | **Linters, type checkers, tests, audits** |
| Adversarial red-team     | —                     | **Agent 13 — builds working PoCs**        |
| Fix verification         | —                     | **Agent 14 — writes verified patches**    |
| `EXPLOITABLE` flag       | —                     | ✅                                         |
| `FIX READY` flag         | —                     | ✅                                         |
| Evidence field on findings | —                   | ✅ (reasoning-only vs tool-backed)         |
| Triggering aggressiveness | Deep reviews only    | **Any code review request**               |
| Target runtime           | ~5 min                | ~7–10 min                                 |

---

## License

MIT — see [LICENSE](./LICENSE).

---

## Acknowledgments

Based on the `ten-agent-code-review` skill structure from Anthropic's skill examples. The chain-of-verification pattern is well-established in the LLM-reliability literature; this skill operationalizes it for code review specifically.

Built with the [skill-creator](https://docs.claude.com) scaffolding.
