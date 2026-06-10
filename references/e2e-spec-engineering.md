# E2E Spec Engineering Rules

**Inject this file** into the **Coder and Tester** whenever the feature has a browser UI with a
live e2e surface (a Playwright/Cypress spec against a real or local-dev backend). The Coder
needs it because rule #5 is a build-time obligation (every mutation must ship a capturable
success signal). The Tester needs it because it writes/extends the spec. The Reviewer gets only
a one-line pointer. A pure backend/library repo pulls NONE of this — there is no browser loop
(see SKILL.md Step 4.5a).

Distilled from two real long-running Playwright lifecycle specs. Every rule states its WHY.

=== E2E SPEC ENGINEERING ===

**1. ONE stapled spec — extend in place, never fork.** Each app repo has exactly one canonical
live spec (e.g. `e2e/smoke.spec.ts` / `e2e/lifecycle.spec.ts`). Add a new protocol surface as a
new `Flow N` / `Stage N` entry in that file — do NOT create a per-feature spec. WHY: the
expensive setup cost (cold boot, seeding, login) amortizes across stapled flows, and cross-flow
regressions surface — flow 7 breaking flow 3's state is exactly the bug a per-feature spec
never sees.

**2. Cold-boot every run.** Wipe persistent state (IndexedDB, localStorage, test databases) and
boot the environment fresh at the start of every run; never reuse warm state. WHY: warm-state
"optimization" causes partial-state corruption that wastes more time than the cold boot saves.

**3. Structural assertions ONLY.** Assert testids, `data-*` attributes, URL regexes, count
deltas, and deterministic CODE-OWNED messages (strings your own code sets on a resolved
mutation). NEVER assert a hardcoded id, address, or timestamp — those move every run.
Distinguish success from failure STRUCTURALLY (assert `data-variant="success"`, not just
visibility of a toast that also appears on error).

**4. Locale-agnostic selectors.** Match labels with a locale-tolerant regex and force the app's
locale in an init script BEFORE first render. WHY (a real trap): a machine with a non-English OS
locale rendered every i18n string in another language, so English text selectors silently
missed — worse, a text-fallback selector clicked the language-toggle BUTTON instead of the
intended option and broke the whole flow. Force the locale; pick options by symbol/testid, not
DOM order or display text.

**5. Evidence-capture ⇒ EVERY mutation MUST ship a capturable success signal.** This is the
load-bearing cross-cutting rule and it is a CODER obligation. The e2e captures proof of each
mutation by reading a machine-readable artifact out of the success notification (e.g. a link
containing the transaction/operation id). A mutation with no success signal is UNTESTABLE —
proven: a cancel flow failed e2e capture ("id not found in toast") until a success toast was
added at the call site. Every user-facing mutation the Coder writes must surface one.

**6. Multi-actor testing is mandatory for multi-role protocols.** A marketplace/lending/chat
protocol has two+ roles; a single-account test can never prove the role split. Use two distinct
test identities (canonical, documented test credentials — never hardcode freshly generated
secrets) and switch between them inside one run. Watch for silent preconditions in the auth
flow (e.g. a restore form that silently never submits below a minimum password length). A
lifecycle only counts as LIVE-PROVEN once every role has been exercised in one chained run.

**7. Console-warn forwarding into the runner log + a TIGHT allowlist with rationale.** Forward
the app's diagnostic `console.warn`/`console.error` lines into the test runner log — a stage
that fails with zero captured evidence is undebuggable (a stage failed twice that way before
warns were forwarded). Maintain an environmental-noise allowlist where EACH suppressed entry
carries a one-line rationale; never blanket-suppress.

**8. Tolerant-but-loud flows.** Wrap each flow in its own try/catch producing a `FlowResult`;
record any anomaly into `report.aberrations`. WHY: one flow's failure must never mask the rest —
all flows run, and the report shows exactly which broke.

**9. Report JSON.** Emit a single report object: `FlowResult[]` (name, status, evidence id,
skip_reason, error, trace) + `aberrations: string[]` +
`todoChecks: Record<name,"PASS"|"FAIL: …">` + per-flow evidence digest. Every named check that
fails ALSO pushes a string into `aberrations`. This is the live-proof loop's machine-readable
exit condition (SKILL.md Step 4.5c).

**10. Timeout-budget discipline.** Document the timeout budget and treat a timeout as a REAL
stuck operation, not a budget shortfall. Do NOT keep raising the cap to mask a hang — if the run
hits the runner's max it is a stuck-mutation failure to debug, not a number to bump.

**11. Machine-safety header.** Open the spec with a machine-safety comment block: gate the run
on free memory (the SKILL.md 0b resource gate), boot exactly ONE heavy harness (never two in
parallel), throttle any bulk setup loops with awaited yields (a synchronous batch can OOM an
in-process VM into a host-freezing swap death), and justify any `force:true` click and the
headless/headed choice inline. If resources are below the floor the live run is DEFERRED — the
spec is still WRITTEN correctly and gated by typecheck/build.

=== END E2E SPEC ENGINEERING ===
