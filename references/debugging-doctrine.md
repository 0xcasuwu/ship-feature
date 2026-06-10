# Debugging Doctrine

**Inject this file** into the **Tester** (it does the verification/repro work) and paste it into
the **Step 4.5d focused-Coder** prompt (the live-proof loop's debugging IS this doctrine). It is
domain-agnostic — useful on any repo where a failure must be root-caused, but most load-bearing
where a single live iteration is expensive (a 10–20 minute cold boot, a slow CI cycle, a
hardware flash).

Every rule states the WHY — each was distilled from a real multi-day debugging campaign where
ignoring it burned hours.

=== DEBUGGING DOCTRINE ===

**1. Fast reproducer FIRST.** Before a single expensive live iteration (browser cold boot, full
stack spin-up, device flash), build a cheap reproducer — a node/CLI harness, a unit-level
driver — that exercises the suspect path in seconds instead of minutes. In the campaign that
produced this rule, all three root causes were found via a ~17-second node-side harness, none
via the 10–20-minute browser boots. Respect the resource gate: one heavy harness at a time.

**2. A/B with known-good artifacts in BOTH directions.** Run a foreign KNOWN-GOOD artifact
through the suspect path AND the suspect artifact through a proven path — one run discriminates
content-vs-path. Proven: pushing a known-good binary through a suspect deploy path proved the
path executes (so the bug was the input, not the path); running the suspect read through a
working sibling's read path proved the contract returned valid data (so the bug was the
client-side wrapper, not the contract). One A/B run replaces hours of one-sided guessing.

**3. Never diagnose through an unverified read layer.** A "deploy succeeded" / "balance is X"
claim is meaningless until you have BOTH a succeeding write AND a read layer you've verified
against a known-good value. A multi-day "display bug" hunt was wasted theorizing about the write
path while the data existed all along — the READ wrapper was broken in that environment. Verify
the read layer against a known-good holding before you trust anything it tells you. And fix the
read ROUTE — don't chain a fallback reader on top of a broken one.

**4. Read post-state before theorizing.** Trace the operation / read the system's post-state
BEFORE forming a hypothesis. ~12 hours were once burned on a "write bug" that a single trace
would have settled in seconds — the write HAD succeeded; the bug was a parse error in the
reader. Trace first, theorize second.

**5. Monitor scripts match FAILURE signatures, not just the success string.** When watching a
live or background run, grep for the KNOWN revert/error/empty markers of your stack — not only
the pass string. A monitor that only watches for "PASSED" will sit forever on a silent failure.
Maintain a list of your project's failure signatures and check all of them.

**6. Peel one layer per live run.** Each expensive live iteration exposes the NEXT blocker, not
the last one — budget for a sequence, not a single shot. A real campaign peeled five distinct
layers across sequential runs (a dead UI control → a wrong-element selector → a missing test
fixture → a wrong API opcode → a broken read path). Expect to fix one layer, re-run, and meet
the next; carry the evidence forward each time.

=== END DEBUGGING DOCTRINE ===
