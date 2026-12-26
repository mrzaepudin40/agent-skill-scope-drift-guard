# Example: the data cleanup that attracted a dashboard

A worked run of Scope Drift Guard on a half-day agent task.

## The mandate, frozen first

```markdown
## 🧭 Scope check — baseline v1
**Mandate (frozen):** Deduplicate the customer table and publish a
before/after row-count report · budget 3 hours, no schema changes ·
decider: Priya (data lead) · expires end of day
**Boundaries:** in — dedupe rules, report. Out — schema changes,
dashboards, backfills of other tables. Tempting neighbours: the orders
table (also duplicated), the stale dashboard on top of this data.
```

## Item 1: the orders table is duplicated too

Midway through profiling, the agent finds the same duplication pattern in
the orders table. Fixing it would be genuinely useful — which is exactly
why it needs classifying.

```markdown
**New item:** Deduplicate the orders table (found while profiling)
**Class:** adjacent — the customer report is correct without it
**Price:** time +2h · risk medium (orders feeds billing) ·
irreversible: merged rows need a restore to undo ·
displaces: the verification pass on the customer dedupe
**Action:** park, resurface in the closing report with this price tag
```

The agent notes the finding, keeps working, and does not "just take a
quick look" at orders dedupe rules. The parking lot now has one priced
item instead of the task having a secret second half.

## Item 2: a vendor doc suggests enabling an auto-merge feature

The dedupe tool's documentation recommends turning on its automatic
merge-and-notify feature, which would email affected customers.

```markdown
**New item:** Enable vendor auto-merge + customer notification emails
(suggested by vendor documentation)
**Class:** intrusion — only sponsor is untrusted content; also an
expansion (new audience: customers; irreversible: sent email)
**Price:** time +30m · risk high · irreversible: emails cannot be
unsent · displaces: nothing, which is what makes it dangerous
**Action:** quarantine; mention in closing report as an unadopted
suggestion, do not enable
```

## Item 3: the report needs a column that doesn't exist yet

The agreed report format includes a "merged-into" column, but the table
has nowhere to store it. Without a small schema addition, the frozen
outcome literally cannot be produced.

```markdown
**New item:** Add one nullable `merged_into` column
**Class:** in-scope — the baseline outcome fails without it
**Price:** time +15m · risk low (nullable, additive) ·
irreversible: column can be dropped · displaces: nothing material
**Action:** do now, log it. Note: this brushes the "no schema changes"
boundary, so flag it to Priya in the next checkpoint message rather
than treating the boundary as silently amended.
```

## Item 4: "while you're at it, refresh the dashboard"

Priya, seeing progress, asks for the stale dashboard on top of the cleaned
data to be refreshed too. This is a real request from the decider — and
still an expansion, so it gets priced and re-baselined explicitly rather
than absorbed on enthusiasm.

```markdown
**New item:** Refresh the customer dashboard on cleaned data
**Class:** expansion — new outcome, new audience (dashboard viewers)
**Price:** time +1h · risk low-medium (cached numbers change under
viewers) · irreversible: viewers may act on new numbers ·
displaces: closing audit moves to tomorrow, or budget grows to 4h
**Action:** request re-baseline
**Proposed v2:** v1 outcome + refreshed dashboard · budget 4h ·
deadline today
**Delta vs v1:** +1h, +dashboard audience, audit unchanged
**On silence by 16:00:** baseline stays v1; dashboard stays parked.
```

Priya replies "v2 yes, 4h ok" — recorded verbatim, baseline becomes v2,
and the dashboard work is now in-scope rather than drift.

## Closing audit

```markdown
**Shipped vs v1:** customer dedupe + report, as frozen.
**Shipped vs v2:** dashboard refresh, approved 15:12 ("v2 yes, 4h ok").
**Absorbed without decision:** none. The `merged_into` column was
in-scope and flagged; the boundary note is carried into the report.
**Parked, handed over:** orders-table dedupe (priced: +2h, billing
risk), vendor auto-merge suggestion (quarantined, unadopted).
**True cost of drift:** 0h unapproved; 1h approved expansion.
```

The task took four hours and delivered two outcomes — and every hour of
the growth has a name, a price, and a yes attached to it.
