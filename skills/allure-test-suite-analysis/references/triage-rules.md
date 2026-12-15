# Triage rules

Applied per failed scenario. One scenario outline example row (one variant, if the project has variants such as tenants or countries) is one scenario.

## Definitions

- **Failure**: Allure status `failed` or `broken`. `failed` = assertion; `broken` = other error (exception, timeout).
- **Run**: the report being analyzed (in GitLab CI mode the latest finished pipeline that contains the suite's own run
  job; SKILL.md step 2). The "previous runs" in a scenario's Allure history (at most 10) can also include manual runs;
  say so in the evidence.
- **Rerun result**: what the CI's own retest found for a scenario (SKILL.md step 4): `passed on rerun N`,
  `still failing after N rerun(s)`, `not rerun` or `unavailable`.
- **New failure**: passed on the previous run, failed on the latest.
- **Continuing failure**: failed on 2 or more consecutive runs.
- **Flaky**: failed at least twice in the last 14 days with at least one pass in between.

## Decision order

Take the first rule that matches.

1. **Flaky** (decided from history only; a rerun result does not change it). Verdict `flaky`. A task for the user to find
   the cause and fix it; not a new alarm. If it has no pass in the last 2 runs it is a continuing failure instead (rule 2). With fewer
   than 2 runs of history, rules 1 and 2 cannot apply and the scenario is handled as a new failure (rule 3).
2. **Continuing failure.** Look it up as a known bug (SKILL.md step 3).
   - Tracked (the open-issue suite label, an issue link, an issue key in the tags, or a tracker search match, as far as
     the settings define them): verdict `known (tracked)`. The rerun result is only evidence.
   - Not tracked: treat it as a new issue and go to rule 4. The rerun result is only evidence: it already failed on 2 consecutive runs.
3. **New failure** and not flaky: use its rerun result (SKILL.md step 4).
   - `passed on rerun N`: verdict `hiccup`. Done.
   - `still failing after N rerun(s)`: go to rule 4.
   - `not rerun` or `unavailable`: go to rule 4 and say that the hiccup check could not be done, and why.
4. **Still-failing issue.**
   - If the settings define variants: fails for only one variant while the same scenario passes for the other(s): verdict
     `test data` (the data for that variant changed). Likely, not certain.
   - Otherwise: verdict `product defect` or `broken test`. The user must act either way. Lean on the failure:
     an assertion failure (`failed`) leans `product defect`; a non-assertion error, timeout or `broken` leans
     `broken test` (or environment). Always say it is a leaning.

Verdicts: `hiccup`, `flaky`, `known (tracked)`, `test data`, `product defect`, `broken test`.
There is no "unreported failure" verdict.

## Evidence checklist

Collect what applies, and cite it in the verdict:

- assertion failure or other error (`statusMessage`, top of `statusTrace`)
- history: statuses per run, flaky check, new failure or continuing
- rerun result from the CI's retest (passed on rerun N, still failing, not rerun, unavailable), and for a still
  failing scenario whether the rerun fails with the same message
- Allure's own flags `flaky`, `newFailed`, `newBroken` as a cross-check; report a disagreement with your own result
- teardown / run log lines around the failure (in GitLab CI mode `get_job include: ["log"]`, read in slices)
- same scenario on the other variant(s) in the same run, if the project has variants
- tracker match: issue link, key in tags, search (SKILL.md step 3; status unknown if the lookup failed)
- recent commits touching the scenario's source file or step definitions (`git log -- <path>`, or `list_commits` with a
  path in GitLab CI mode), and whether the failure is only in one environment
- if an id (for example an order or customer id) appears in the log, tell the user to look it up in the logging system
  (this skill does not query one)

## Confidence

`high`: history and error agree and the rule matched cleanly. `medium`: one piece of evidence is missing or leans
the other way. `low`: you are guessing between product defect and broken test. Say what would raise it.

## Edge cases

- **No history for the scenario** (first run on a branch, or a new scenario): you cannot show it passed before. Treat it
  as a new failure (rule 3), and say "no history available" in the evidence and lower the confidence one level.
- **Allure's `flaky` flag is not your rule.** It may disagree with the definition above (for example `flaky: true`
  on a scenario whose history has no passes at all). Apply the definition above (failed at least twice in 14 days with a
  pass in between) and report the disagreement.
- **All variants fail the same way:** the one-variant rule (rule 4) does not apply; use the assertion-or-error leaning.
- **Error is a deserialization of an unknown enum value** (e.g. `Cannot construct instance of ...Enum ... Unexpected
  value`): the API returns a value the generated client does not know. Lean `broken test` (a generated API client or
  model needs updating), and say the API change may be the real cause.
- **A linked or tagged issue only counts as tracking if it is an open bug.** Check its type and status with the
  tracker's get-issue tool. A link to a Done/Closed/Cancelled issue is history: do not mark the scenario
  `known (tracked)`; say "linked to resolved issue X, possible regression". A tag key that is a story or task, not a
  bug, is not tracking either. The open-issue suite label, if the settings define one, always counts.
- **The retest is part of the same run, not a new run.** The scenario's Allure history normally only has the original
  run: the rerun results do not enter it. A scenario that fails in the original run and still fails in the rerun is not a
  "continuing failure" because of that; continuing means it also failed in the previous run.
- **A rerun result is evidence, not a verdict by itself.** A flaky or continuing scenario that passed on the rerun keeps
  its verdict (`flaky`, `known (tracked)`, or rule 4); say in the evidence that it passed on rerun N. Only a new,
  non-flaky failure that passed on the rerun is a `hiccup`.
- **Rerun result is `not rerun`** (the retest results do not list the scenario): the CI never reruns some scenarios (for
  example test data creation); handle it as `unavailable` and say it was not rerun.
- The settings may list examples of earlier cases; use them to judge similar ones.
