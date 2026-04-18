---
name: rechecker
description: Run Rechecker — a 15-agent chain-of-verification code review with pre-flight lint/test grounding, adversarial red-team with working proof-of-concepts, and a fix-verifier that produces ready-to-apply patches. Use this skill whenever the user asks for ANY code review, PR review, diff check, audit, pre-merge or pre-release check, or asks Claude to look over code — not just "deep" or "paranoid" reviews. Trigger on phrases like "review this", "check my code", "look at this PR", "audit this", "find bugs in", "what am I missing", "is this safe to ship", "dig deep", "catch everything", or any request handing Claude code for eyes on it. Default to this skill over a single-pass review whenever code is on the table. Produces a report with findings by severity, EXPLOITABLE flags for proven vulns, FIX READY flags for verified patches, contested findings, and a ground-truth summary.
---

# Rechecker

**Fifteen agents. Chain of verification. Red-team with PoCs. Fix-verifier with patches.**

This is the successor to the ten-agent code review. Same core idea — each agent adds a lens *and* pressure-tests every prior finding — expanded with three new specialist lenses, an adversarial red-team, a patch-producing fix-verifier, and a grounded pre-flight step that feeds real lint/type/test output into the chain.

## What this skill does

Rechecker orchestrates fifteen specialized subagents arranged in a **chain of verification**. Each specialist plays two roles:

1. **Specialist** — applies one narrow lens to the code.
2. **Verifier** — confirms, refutes, or refines every finding produced by the agents that came before it.

On top of that base, two late-chain agents turn the review into something more actionable than a list of opinions:

- **Agent 13 (Red-team)** tries to build working proof-of-concepts for the highest-value findings. A successful PoC flips a finding from "plausible" to `EXPLOITABLE`.
- **Agent 14 (Fix-verifier)** writes minimal patches for the critical and exploited findings, verifies they hold up, and flags them `FIX READY` for the human to apply.

The payoff: breadth (fifteen lenses), depth (every claim is scrutinized), grounding (real tool output, not guesses), and actionability (the report tells you what to fix *and* ships you the patch).

## When to run

Default to running Rechecker **whenever the user hands over code and wants eyes on it**. Examples:

- "Review this PR."
- "Check this code before I ship."
- "Can you look at my auth module?"
- "Is this safe to merge?"
- "Find anything wrong with this."
- "Audit this service."
- "What am I missing here?"
- "I need a thorough/paranoid/deep review."

Do **not** run the full chain for trivial requests: "does this typo check pass", "is this line idiomatic", "format this snippet", "what does this function do". Those are single-pass concerns. If in doubt, ask the user whether they want the full Rechecker pass or a quick look — but default to the full pass when they're handing over a unit of work (a file, a diff, a feature branch).

## Inputs

You need, at minimum:
- **The code** — a file, a diff, a directory, or a PR URL.
- **The context** — what the code is supposed to do, what stack it's in, what the user is most worried about. If the user hasn't said, ask briefly before spawning the chain. A 30-second clarifying question saves fifteen agents from guessing.

If the code is longer than ~2000 lines, ask the user which parts to focus on. Fifteen agents reviewing 20k lines will produce noise, not signal.

## Step 0: Pre-flight Ground Truth bundle

Before spawning any agents, run whatever's available to **ground the review in real output**. This one step is the single biggest reason Rechecker beats single-pass review: agents that have real linter and test output at hand make far fewer hallucinated findings.

Depending on what's present in the code's repo, run and capture:

- Linters: `ruff`, `eslint`, `clippy`, `rubocop`, `shellcheck`, `golangci-lint`, etc.
- Type checkers: `mypy`, `pyright`, `tsc --noEmit`, `cargo check`, etc.
- Tests: whatever test runner exists. If tests are slow, run a quick subset — even a partial run is useful.
- Dependency audits: `npm audit`, `pip-audit`, `cargo audit`, `bundler-audit`, SBOM tools.
- Formatters in check-mode, if that's a project norm.

Capture the output into a "Ground Truth bundle" — stdout + stderr + exit code per tool. Keep it concise but complete enough that an agent can cite a specific line of output.

Pass this bundle to every downstream agent. It shows up in their context as the `Ground Truth bundle`. When an agent's guess contradicts a real tool's output, the tool wins — this is enforced in `agents/_shared.md`.

If none of these tools are available (e.g., you're reviewing a pasted snippet with no repo around it), skip this step and tell the user: "Running without Ground Truth — findings will be reasoning-only, which reduces confidence." Proceed anyway.

## The chain

The fifteen agents run **sequentially**. Each agent's prompt is in `agents/<agent-name>.md`. Spawn each via the Agent tool, one at a time, passing the code, the Ground Truth bundle, the user context, and the accumulated findings so far.

| #  | Agent | Focus | Prompt file |
|----|-------|-------|-------------|
| 1  | Mapper | Structure, entry points, assumed contract | `agents/01-mapper.md` |
| 2  | Correctness | Logic bugs, off-by-one, control flow | `agents/02-correctness.md` |
| 3  | Error handling | Exceptions, edge cases, boundaries | `agents/03-error-handling.md` |
| 4  | Security | Injection, auth, secrets, validation | `agents/04-security.md` |
| 5  | Concurrency | Races, shared state, resource leaks | `agents/05-concurrency.md` |
| 6  | Performance | Complexity, hot paths, allocations | `agents/06-performance.md` |
| 7  | Data integrity | Transactions, schema, idempotency, loss paths | `agents/07-data.md` |
| 8  | Dependencies | Supply chain, pinning, CVEs, license | `agents/08-dependencies.md` |
| 9  | Observability | Logs, metrics, traces, rollout posture | `agents/09-observability.md` |
| 10 | Tests | Coverage, quality, flakiness | `agents/10-tests.md` |
| 11 | API design | Naming, contracts, coupling, compat | `agents/11-api-design.md` |
| 12 | Readability | Structure, docs, magic numbers | `agents/12-readability.md` |
| 13 | Red-team | Adversarial PoC generation | `agents/13-redteam.md` |
| 14 | Fix-verifier | Propose + verify minimal patches | `agents/14-fix-verifier.md` |
| 15 | Synthesizer | Dedupe, resolve conflicts, prioritize, final report | `agents/15-synthesizer.md` |

### Why this order matters

Early agents **ground** later agents. The Mapper's structural summary means no downstream agent wastes effort re-discovering the architecture. Correctness and error-handling come before security because many security issues are special cases of "this code doesn't handle input the way it thought it did." Data integrity, dependencies, and observability slot in after the core bug hunt because they're meta-concerns: given the bugs you just found, what are the durable, supply-chain, and operational shapes of those bugs? Tests come after the behavior-focused agents so the Tests agent can ask "what's untested *and* risky." API/readability near the end because they depend on understanding the whole picture.

Then the two power agents: the **Red-team** runs at position 13 because it needs the full finding list to pick its best targets. The **Fix-verifier** runs at 14 because it needs the red-team's PoCs to know which findings are proven (and therefore worth a patch). The Synthesizer, as always, is last.

## The verification protocol

This is the core of the skill. Every agent from #2 through #14 MUST follow it. The prompt files enforce it, but you — the orchestrator — should also check each agent's output conforms before passing it to the next agent. If an agent skipped verification, re-run it with a reminder.

Each agent output has three sections:

### 1. Verification of prior findings

For every finding from earlier agents, the agent chooses **one**:

- **CONFIRM** — "Yes, I agree. Here's additional supporting reasoning: …"
- **REFUTE** — "No, this is wrong. Here's the evidence: …"
- **REFINE** — "Partially right, but the severity/scope needs adjustment: …"

Agents may stay silent on findings outside their expertise, but must engage with anything that overlaps their lens. If the Ground Truth bundle contradicts a finding, agents MUST REFUTE with the evidence.

### 2. New findings

Each finding uses this format:

```
[F#<id>] <severity> — <short title>
  Location: <file:line or function name>
  Issue: <what's wrong>
  Why it matters: <the consequence>
  Evidence: <quoted code, failing test name, linter rule ID, or "reasoning only">
  Suggested fix: <concrete change>
```

Severity levels: `critical`, `high`, `medium`, `low`, `info`.

Finding IDs are globally sequential across the whole chain.

### 3. Dissents

If an agent REFUTES a prior finding, they add a one-line entry to the Dissents list: `F#<id>: I disagree because <reason>`.

### Red-team and Fix-verifier extras

- Agent 13 additionally produces `[PoC for F#<id>]` blocks with `EXPLOITED` / `FAILED` / `INCONCLUSIVE` results. See `agents/13-redteam.md` for the format.
- Agent 14 additionally produces `[Fix for F#<id>]` blocks with unified-diff patches and verification notes. See `agents/14-fix-verifier.md` for the format.

## Running the chain

Here is the orchestration loop. The cleverness lives in the agent prompts, not the glue code.

```
ground_truth = run_preflight_tools(code)   # lint, types, tests, audit

findings = []
for agent in [mapper, correctness, error_handling, security,
              concurrency, performance, data, dependencies, observability,
              tests, api_design, readability, redteam, fix_verifier]:
    output = spawn_agent(
        prompt = read(f"agents/{agent}.md"),
        context = {
            "code": CODE,
            "user_context": USER_CONTEXT,
            "ground_truth": ground_truth,
            "prior_findings": findings,
        },
    )
    findings.append(output)

final = spawn_agent(
    prompt = read("agents/15-synthesizer.md"),
    context = {
        "code": CODE,
        "ground_truth": ground_truth,
        "chain": findings,
    },
)
```

Pass each agent the **full** accumulated chain, not just the last agent's output. Verification is about the whole chain, not the most recent link.

## Timing expectations

This skill targets a **~7-10 minute** end-to-end run (vs. ~5 for the old ten-agent version). The new agents plus the red-team and fix-verifier cost real time, but the red-team and fix-verifier are the ones that most directly save the user time downstream. Specialist agents should produce output in roughly 20–40 seconds each; the red-team gets up to ~90 seconds; the fix-verifier up to ~2 minutes (it's writing and reasoning about diffs); the synthesizer gets a bit more than a specialist.

If the user is in a hurry, you can:
- Skip agents outside their stated concern (e.g. skip Concurrency for a single-threaded CLI, skip Dependencies for a self-contained snippet with no imports).
- Skip the Red-team and Fix-verifier for a "fast" pass — but tell the user what they're giving up. The full chain is the point.
- Cap the Fix-verifier to only `critical` and `EXPLOITED` findings.

Default to running all fifteen — the comprehensive validation is the product.

## Final output

The synthesizer produces a single markdown report saved to the working directory as `review-<target>-<YYYY-MM-DD>.md`. Structure:

```
# Code review — <target>

## Executive summary
<1–3 sentences. Mention EXPLOITABLE findings and FIX READY count if any.>

## Top 3 things to fix first
1. ...
2. ...
3. ...

## Findings by severity
### Critical      (each with Confirmed-by, EXPLOITABLE, FIX READY flags as applicable)
### High
### Medium
### Low
### Info

## Red-team results
<Summary of PoC attempts. EXPLOITED / FAILED / INCONCLUSIVE per target.>

## Ready-to-apply fixes
<List of verified patches from Agent 14.>

## Contested findings
<Anywhere agents disagreed. Both sides shown.>

## Coverage notes
<Which lenses produced the most/fewest findings, anything the chain couldn't evaluate.>

## Ground Truth summary
<2–4 lines: what ran in pre-flight, what passed, what failed. Null if skipped.>
```

Link the report back to the user.

## When things go wrong

- **An agent hallucinates a file or line number.** The next agent should REFUTE, citing the real code. If multiple agents hallucinate, the code handoff probably failed — re-check it. The Ground Truth bundle should help anchor them.
- **Agents start echoing each other.** Verification protocol broke down. Re-run the offending agent with "Your output skipped the verification section — please redo and explicitly CONFIRM/REFUTE/REFINE each prior finding."
- **Findings explode in number.** Fine — the chain surfaces 50+ findings sometimes. The synthesizer triages. Don't suppress upstream.
- **Red-team produces no EXPLOITED PoCs.** This is a real result, not a failure. The synthesizer should state it plainly: the code defends against the attempted attacks. Don't fish for something to flag.
- **Fix-verifier's patch breaks another finding's assumption.** It's supposed to scan for this. If it slips through, the synthesizer should catch it during conflict resolution — but if you spot it as orchestrator, flag it.
- **Pre-flight tools are missing entirely.** Proceed without Ground Truth and say so in the final report's Coverage notes.

## References

- `agents/_shared.md` — the shared verification protocol, included by every specialist prompt.
- `agents/01-mapper.md` through `agents/15-synthesizer.md` — the individual agent prompts.
