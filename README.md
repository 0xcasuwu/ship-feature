# ship-feature — a Claude Code skill

An autonomous feature-shipping pipeline for [Claude Code](https://claude.com/claude-code):

```
/ship <feature description>
```

Four specialized agents run in sequence — a deep-reading **Planner**, a focused **Coder**, a
rigorous **Tester**, and a skeptical **Reviewer** — each handing off a structured file to the
next under hard quality gates. After review, an orchestrator-driven **live-proof loop** iterates
the feature against your real e2e surface until green. The final verdict is one of:

| Verdict | Meaning |
|---|---|
| `SHIP (LIVE-PROVEN)` | All scorecard checks pass against the real live/e2e surface. Ready to merge. |
| `SHIP (UNIT-PROVEN)` | Unit/contract tests green; a named live gate remains. |
| `NEEDS WORK` | Minor, listed issues. |
| `BLOCK` | Critical issue — wrong behavior, broken invariant, security flaw, or failing tests. |

## Why it works

- **Context pre-seeding.** The orchestrator reads your `CLAUDE.md` / architecture docs itself
  and injects them verbatim into every agent prompt as a `REPO_CONTEXT` block — agents start
  with your invariants, not a blank slate.
- **Structured handoffs with gates.** Each agent writes a `.pipeline/*.md` artifact that must
  end with a completion sentinel (and the Coder's typecheck must PASS) before the next agent
  spawns.
- **Separation of duties.** The Tester documents implementation bugs instead of papering over
  them; the Reviewer is read-only and verifies the diff against every rule, not the Coder's
  claims.
- **Live proof, not vibes.** A txid / 200 response / green unit test is not proof the feature
  works. The live-proof loop runs your one stapled e2e spec, reads a machine-readable scorecard
  (`live-proof.json`), and spawns focused evidence-bearing fixes until it's green — or names
  the exact blocker.
- **Battle-tested doctrine.** The bundled references (debugging doctrine, e2e spec engineering
  rules) were distilled from real multi-day debugging campaigns; every rule states the burn
  that produced it.

## Install

```bash
git clone https://github.com/0xcasuwu/ship-feature ~/.claude/skills/ship-feature
```

(Or clone into `<your-repo>/.claude/skills/ship-feature` to scope it to one project.)

Then in any Claude Code session:

```
/ship add CSV export to the reports page
```

## Adapt it to your project (10 minutes, do this once)

The skill ships generic. Three placeholders in `SKILL.md` want your project knowledge —
see the "Adapting this skill" section there:

1. **Repo table** — your repo paths + one-liners (re-verified against disk every run).
2. **Repo context template(s)** — per repo, the `=== MANDATORY CONTEXT ===` block of invariants
   agents must never violate: source-of-truth rules, banned patterns, safety rules, key files.
   A skeleton is provided.
3. **Domain brain(s)** (optional, high-leverage) — if your domain has non-obvious failure
   modes, distill them into `references/<domain>-brain.md`.
   `references/example-domain-brain.md` is a real worked example (for a Bitcoin metaprotocol)
   showing the shape: numbered facts, each with the WHY, exact recipes, and grep-able failure
   signatures.

Tip: have Claude do the adaptation for you — `"read ~/.claude/skills/ship-feature/SKILL.md and
fill in the repo table, context template, and (if warranted) a domain brain for this repo"`.

## Layout

```
SKILL.md                              the pipeline (read by Claude Code)
references/
  debugging-doctrine.md               injected into Tester + live-proof loop (always)
  e2e-spec-engineering.md             injected into Coder + Tester (browser e2e repos)
  example-domain-brain.md             template/example for your own domain brain
```

At runtime the pipeline writes its handoff artifacts to `<repo>/.pipeline/`
(`spec.md`, `changes.md`, `test-results.md`, `review.md`, `live-proof.json`) — add `.pipeline/`
to your repo's `.gitignore`.

## License

MIT
