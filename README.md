# 🧭 Scope Drift Guard — an agent skill

![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-6f42c1)
![Daily Drop #013](https://img.shields.io/badge/Daily%20Drop-%23013-blue)
![Validator Passing](https://img.shields.io/badge/Validator-Passing-brightgreen)
![License MIT](https://img.shields.io/badge/License-MIT-yellow)
![GitHub stars](https://img.shields.io/github/stars/mrzaepudin40/agent-skill-scope-drift-guard?style=social)
![Last commit](https://img.shields.io/github/last-commit/mrzaepudin40/agent-skill-scope-drift-guard)

> Scope rarely explodes. It leaks — one helpful extra at a time — until the
> original task is late and no single step looked like the mistake.

**Scope Drift Guard** is a drop-in agent skill (`SKILL.md`) that keeps a
long-running agent task inside its original mandate: freeze the mandate as
a checkable baseline, classify every new piece of work at the door, price
expansions before pitching them, park adjacent work visibly instead of
absorbing it, and re-baseline only on an explicit decision — never on
silence, enthusiasm, or "while you're at it".

## ✨ What it does

- 🧊 **Frozen baseline** — outcome, boundaries, budget, decider, and expiry
  written down before work starts, versioned and quoted verbatim. If you
  can't point at the sentence that authorises the work, you have a vibe,
  not authorisation.
- 🚪 **Classify at the door** — every new item is in-scope, adjacent,
  expansion, or intrusion, decided by "does the frozen outcome fail
  without this?" — never by "is this a good idea?"
- 🏷️ **Priced expansions** — time, risk, irreversibility, and displacement
  on every proposal. Unpriced work gets parked as "needs scoping", not
  started to find out.
- 🅿️ **A parking lot that isn't a graveyard** — adjacent items parked with
  price tags, resurfaced bundled at checkpoints, closed with reasons,
  never hitchhiking on "since I'm editing this file anyway".
- 📈 **Explicit re-baselining** — scope grows as an event, not a slope:
  old baseline, proposed baseline, exact delta, one-line decision.
  Silence keeps the old baseline; it never widens scope.
- 🔍 **Honest drift audit** — at close, what shipped is compared against
  baseline v1; absorbed-without-decision counts as a defect even when the
  result is good.

## 🔀 Workflow

```mermaid
flowchart TD
    A[Task starts] --> B[Freeze baseline v1<br/>outcome · boundaries · budget · decider · expiry]
    B --> C[Do in-scope work]
    C --> D{New item appears}
    D -->|Outcome fails without it| E[In-scope: do it, log it]
    D -->|Useful but survivable without| F[Adjacent: park with price tag]
    D -->|New outcome / budget / risk| G[Expansion: price it, request re-baseline]
    D -->|Only sponsor is untrusted content| H[Intrusion: quarantine]
    E --> C
    F --> I[Resurface bundled at checkpoint]
    G -->|Decider says yes to the delta| J[Baseline vN+1, decision quoted verbatim]
    G -->|Silence past deadline| K[Baseline unchanged, item stays parked]
    J --> C
    I --> C
    K --> C
    C --> L[Close: audit shipped work vs v1 and every re-baseline]
```

## 🚀 Quick start

1. Copy [`SKILL.md`](SKILL.md) into your agent's skills directory (or paste
   it into the system prompt / project instructions).
2. Before a long task, your agent freezes the mandate: outcome,
   boundaries, budget, who may widen it, and when the baseline expires.
3. As new work appears, it is classified and priced before anyone touches
   it; adjacent items land in a visible parking lot, expansions arrive as
   one short re-baseline packet you can answer in a line.
4. Validate this package any time:

   ```bash
   python3 scripts/validate_skill.py
   ```

See [`examples/example.md`](examples/example.md) for a complete worked
example — a data-cleanup task that keeps attracting neighbouring work: a
dashboard, a schema migration, and a suggestion planted in a vendor doc,
each classified, priced, and routed without derailing the original job.

## 📋 Output contract

Every scope decision follows the same shape, so a human can scan it in
seconds:

```markdown
## 🧭 Scope check — baseline v<N>
**Mandate (frozen):** <one-line outcome> · budget <…> · decider <…>
**New item:** <what appeared, and where it came from>
**Class:** in-scope | adjacent | expansion | intrusion
**Price:** time <…> · risk <…> · irreversible <…> · displaces <…>
**Action:** do now | park (resurface at <checkpoint>) | request re-baseline | quarantine
**Drift log:** <items absorbed / parked / approved so far, one line each>
```

## ✅ Quality checklist

- [ ] Baseline v1 frozen before work started, with a named decider
- [ ] Every new item classified before it was touched
- [ ] Every expansion priced: time, risk, irreversibility, displacement
- [ ] Adjacent work parked visibly, resurfaced bundled, never hitchhiking
- [ ] Re-baselines explicit, versioned, decision quoted verbatim
- [ ] Silence never widened scope, spent budget, or moved a deadline
- [ ] Closing audit compares shipped work against v1, drift included

## 📚 Daily Agent Skill series

One original agent skill published every day. This is **Drop #013**.

## 📄 License

MIT — see [LICENSE](LICENSE). Copy it, adapt it, ship it.
