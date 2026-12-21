# Report format

Plain text in chat, readable at a glance in a terminal. Order: one block per suite, then "Retest", then "Could not
check".

## What never goes in the report

- **Skipped scenarios.** Never mention them, not even their count: scenarios are skipped on purpose.
- **Which settings were used**, unless it is the repo's own config (see SKILL.md, step 1). Say nothing about a repo
  having no config file or about a fallback config or the built-in defaults being used.

## Green suite: one line

`staging api-regression: green, 130 scenarios (pipeline 625692, <link>) - no further action needed`
(local mode: `api-regression: green, 130 scenarios (report <directory>) - no further action needed`)

If every suite checked is green, keep the whole report to these lines (plus "Could not check" only when something
applies), and end with `All suites passed. No further action needed.`

## Action required

When any suite has failures, finish the report with an "Action required" list, after "Could not check". One numbered
item per scenario or job failure that needs the user, most urgent first, each stating exactly what to do and where:
`1. staging api-regression, "<scenario>" (tenant-a): report a bug for the Error reading entity failure; no issue
tracks it.` Items come from the "Next action" column. Scenarios that need nothing (`known (tracked)`, hiccups
that passed on the rerun) are not listed there; say `No action needed for: <suites or scenarios>` in one line instead.
If retest data is unavailable or something could not be checked, say what the user must check by hand.

## Suite with failures

```
staging api-regression: 4 of 130 failed (pipeline <id>, <link>, run <date>)
Known + new = total failed: 1 + 3 = 4   (known = scenarios with an issue link/key/match; tracker lookup: ok | unavailable: <error>)

| Scenario (variant) | Verdict | Confidence | Evidence | Next action |
| ... | broken test (leaning) | medium | broken: "Error reading entity ...", fails on tenant-a and tenant-b, no history | check generated client version |
```

- One row per scenario example row (so with variants, one variant = one row). Group identical failures only in the evidence text.
- Verdicts: `hiccup`, `flaky`, `known (tracked)` (with issue key and status; status "unknown" if the tracker lookup failed), `test data`, `product defect`,
  `broken test`. A leaning is written "(leaning)".
- Evidence: the assertion or error line, the history in one phrase ("failed 3 runs in a row", "passed on previous
  run"), the rerun result ("passed on rerun 1", "still failing after 1 rerun", "not rerun"), the other variant's result,
  the issue key. Mention any disagreement with Allure's `flaky`/`newFailed` flags.
- Next action is for the user only (the skill only reads): "fix flaky test", "report a bug", "check the
  data for <variant>", "nothing, tracked in PROJ-123".

## Not finished or missing runs

`production smoke: latest pipeline <id> still running, not checked`
`<suite>: no finished run with its run job found (artifacts may have expired)`

## Retest

What the CI's own retest found (the skill reruns nothing), one line per suite with failures:

`Retest staging api-regression (job <id>, <link>, 1 rerun): 2 failed scenarios rerun, 1 passed (hiccup), 1 still fails.`
or `No retest data for staging api-regression: <no retest in this pipeline | retest job skipped | reruns
switched off | the test run did not finish (see the retest log) | no Retest section in the settings>. The hiccup check could not be done.`
If the failures were flaky, continuing or known, say `Retest not decisive: ...` and what it showed
(`passed on rerun` is evidence only for those).

## Could not check

List only what applies: lookups in the logging system for ids found in logs (give the ids), what was deployed to the
environment, the tracker lookup if it failed.

## Job failed without test failures

`staging api-regression: run failed without test failures (pipeline <id>, <link>): <cause from the log>.
Result unconfirmed.` No table.

## Issue keys without a status

If the tracker lookup failed, a scenario that links or tags an issue key is still listed with that key, and the report states
that its status is unknown: `known (tracked): PROJ-123, status unknown (tracker lookup unavailable)`.
