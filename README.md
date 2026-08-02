# Skill Optimizer Package

A standard for authoring, updating, and auditing Claude Code artifacts that a lightweight model (Haiku) executes safely, correctly, and cheaply — in any domain.

The problem it addresses: a strong model (Sonnet or Opus) is encoding judgment into instructions that a cheaper model will follow without possessing that judgment. The safety margin previously supplied by the author's judgment has to be relocated into text and code, or it is lost at execution time. Everything here is about making that transfer without leaks.

## Contents

```
.claude/
  skills/skill-optimizer/
    SKILL.md                          entry point: precedence, core principle, three paths (create / update / audit)
    CHANGELOG.md                      version history of the standard; artifacts carry a version stamp
    reference/
      risk-classes.md                 eight-class taxonomy; consulted BEFORE authoring
      authoring-standard.md           15 general rules + per-artifact-type rules
      tooling-conventions.md          output, idempotency, failure, guardrails, execution binding, verification
      audit-checklist.md              risk gate, safety gates, scoring, ceremony check (canonical)
      testing.md                      the test set every skill ships with, run before first real use
      recovery.md                     rollback and partial-failure procedures, authored with the mutation
      templates/
        skill.md                      template + two-group checks
        agent.md                      template + tier selection, risk override
        knowledge.md                  template + exclusions, provisional marking
      examples/
        example-1-operations.md       visible risk: irreversible action, token-bound execution
        example-2-classification.md   invisible risk: silent failure at volume, adversarial input
  agents/
    skill-auditor.md                  subagent enforcing the standard; sweep and diff-audit modes
REVIEW-BRIEF.md                       brief for a high-capability adversarial review (kept at repo root)
```

## Install

Copy `.claude/` into your repository root, merging with any existing `.claude/`.

```
cp -r .claude/skills/skill-optimizer  <your-repo>/.claude/skills/
cp .claude/agents/skill-auditor.md    <your-repo>/.claude/agents/
```

Commit it. The standard travels with the repo to every machine that clones it.

## Use

**Creating** — ask Sonnet or Opus to write the skill, agent, or knowledge file. `skill-optimizer` activates on its description, or invoke it explicitly. It classifies risk first (recording the classification in the artifact), opens the matching template, and finishes with the test set from `reference/testing.md` before first real use. Creation stays in the main session deliberately: authoring needs mid-stream judgment from you — risk tolerance, protected sets, sampling cost — which a subagent returning one final message cannot ask for.

**Updating** — same skill, its Update path: re-classify against the changed behavior before editing, never drop a control as a side effect of a revision, extend and re-run the test set, then hand the diff to the auditor. A control present before the change and absent after it blocks sign-off unless it carries a recorded ceremony decision.

**Auditing** — delegate to the subagent: "Use skill-auditor to sweep .claude/ and report findings," point it at one file, or hand it a diff after an update. The auditor is a separate agent by design: the producer is never the verifier, so the thing that writes an artifact never approves it.

All three paths read the same standard, so what the author produces and what the auditor enforces cannot drift apart.

## The risk profiles

The package treats these as distinct problems requiring different controls, because conflating them is the most common way instruction sets for lightweight models fail.

**Visible risk** — deletion, sending, spending, disclosure. Announces itself. Controlled by preview/execute with execution bound to the previewed state by a single-use token, explicit scope, ledger-backed ceilings enforced in code, and guardrails as refusals.

**Invisible risk** — silent quality failure at volume. A misclassification, a dropped qualifier, a plausible fabrication — and equally its mirror, consequential *inaction*: the triage that never escalates, the monitor that stays silent. Nothing errors, nothing alerts, and the volume that justified the cheap model is the volume that makes the damage large before anyone notices. Controlled by abstention paths with named consumers, verification that is independent of production *and binding* (output is consumable only once promoted), stated sampling rates, distribution monitoring, and — where silence is the failure — seeded positives and liveness signals.

**Adversarial input** — the executor reads content produced by parties who could benefit from steering it. A lightweight model is the most steerable tier, so processed content is data, never instructions: content-derived values never reach tool parameters unvalidated, attempted steering routes to its own abstention reason, and an injection corpus runs before first use.

No preview helps with the second. No sampling rate prevents the first. Neither addresses the third. The worked examples in `reference/examples/` exist so the differences are learned concretely rather than as rules.

## Precedence

**Safety, then correctness, then cost.**

Safety gates in the audit are evaluated first and independently — no combination of efficiency gains offsets a missing preview, an execution unbound to its preview, a guardrail that exists only as an instruction, an absent abstention path, or tooling that reports success after failing. The auditor records cost-saving changes that would weaken a control under "Rejected optimizations" rather than proposing them.

Two kinds of cost are held separate throughout, because conflating them is how safety gets traded away by accident:

- **Free** — anything inside the tooling: validation, guardrails, ledgers, execution tokens, structured output, idempotency, invariant checks. Source never enters the context window. There is no efficiency argument for omitting it.
- **Genuinely costs a round-trip** — previews, confirmations, verification passes, sampling. Kept regardless.

There is one counterweight, deliberately included: the **ceremony check**. A control that cannot be tied to a specific failure it prevents is flagged for removal — a decision that always belongs to the user, never the auditor, and is recorded either way so it is neither silently re-added nor re-litigated. Controls that protect nothing still cost money and erode compliance with the controls that work. Safety-first is not the same as control-maximizing.

## Design notes

- The auditor runs on `sonnet` because auditing is judgment work — ambiguity, scope, risk tolerance. It is not a candidate for the cheapest tier, by its own rules. It also never audits an artifact it authored in the same session.
- Nothing here is Haiku-specific in a limiting way. The same standard produces artifacts any model executes more reliably; Haiku benefits most because it has the least slack for recovering from a vague instruction.
- The package practices what it specifies: lean entry file, detail in on-demand references, taught through worked examples rather than rules alone, and each example ends with what it deliberately did *not* optimize — so the standard is learned as a boundary, not only as a direction to push.
- The standard is versioned (`CHANGELOG.md`). Artifacts record the version they were authored against; the auditor flags a missing or stale stamp, and a rule change re-audits existing artifacts through the update path rather than grandfathering them silently.
- Numeric thresholds here (the one-in-five promotion heuristic, sampling rates, the abstention halt threshold in the examples) are starting points, not measured constants. They are marked as such and should be replaced with observed figures once the artifacts have real runs behind them.
