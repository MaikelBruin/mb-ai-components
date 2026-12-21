---
name: allure-test-suite-analysis
description: Use when asked to triage or analyze the failures of an Allure test report (an Allure 2 JSON report in a local directory or in CI job artifacts), to find out which failed scenarios are hiccups, flaky, already tracked, test data problems, product defects or broken tests. Arguments, all optional - report=<directory> for a report on disk; [env] [suite] [pipeline-id] [repo=<GitLab project path>] for a GitLab CI run; fallback-config=<path to a settings file>.
---

# Allure test suite analysis

Analyzes ONE run of ONE test suite from its Allure report and tells the user what each failed scenario is: `hiccup`,
`flaky`, `known (tracked)`, `test data`, `product defect` or `broken test`, each with evidence and a confidence level.

It works on any Allure 2 JSON report (`widgets/`, `data/`, `history/`):

- **Local mode:** the report is a directory on disk (`report=<directory>`).
- **GitLab CI mode:** the report is in the job artifacts of a pipeline. Picking the run and reading its artifacts is
  `references/gitlab-ci.md`. Other CI systems: download the report and use local mode.

Nothing is rerun by this skill. If the CI reruns failed scenarios itself, the skill can read those results (step 4).

This skill contains no project facts. Everything specific to a project (suite names, variants such as tenants or
countries, issue tracker, CI job names, rerun layout) comes from a settings file, see step 1. The report layout and how
to read it: `references/allure-report.md`. Rules: `references/triage-rules.md`. Report: `references/report-format.md`.
Adopting the skill for a project: `README.md`.

## Rules you must not break

- A failure is an Allure status `failed` or `broken`. `skipped` is not a failure; leave skipped scenarios out of the
  report.
- You only read. Never create, retry, cancel or update a pipeline, never write to an issue tracker or chat, never edit
  code. Nothing is rerun by this skill.
- Never present a guess as certain. Every verdict lists its evidence and a confidence level.
- Never read a whole large file or log. Use the small files and slices in `references/allure-report.md`.
- In GitLab CI mode the extra rules of `references/gitlab-ci.md` apply (job status over pipeline status, no GitLab
  Pages URLs).

## Workflow

### 1. Load the settings and resolve the source

**Tools.** Local mode needs only file access (reading files, a shell). GitLab CI mode needs the GitLab MCP tools named
in `references/gitlab-ci.md`. A tracker lookup needs the tools the settings name. If a tool is deferred (its schema not
loaded yet), load it first; in Claude Code that is ToolSearch (`select:<name>,<name>`). If a needed server is not connected or not authenticated, stop and tell
the user, except for the tracker: without it the skill still works and reports issue statuses as unknown.

**Settings.** The settings file is plain prose; its sections are in `templates/config.template.md` (all optional):
defaults, CI, variants, known bugs, retest.

1. The repo's own config, `.claude/allure-test-suite-analysis.config.md`, or if that does not exist
   `.agents/allure-test-suite-analysis.config.md`: in local mode in the current directory, in GitLab CI mode in the
   analyzed repo (`references/gitlab-ci.md`). If both exist, use the `.claude/` one.
2. Otherwise the file given as `fallback-config=<path>`, read as its own opening paragraph says.
3. Otherwise the built-in defaults: no variants, no tracker lookup, no open-issue label, no rerun data.

The first one that exists is used completely; never merge two. Mention the settings in the report **only when the repo's
own config was used** (call it "repo config"). Using a fallback or the built-in defaults is normal: never mention it.

**Source.**

- `report=<directory>` (local mode): the directory must contain `widgets/summary.json` and `data/categories.json`;
  otherwise stop and say what is missing. There is no run to pick: the report is the run.
- Otherwise GitLab CI mode: follow "Resolve the target" in `references/gitlab-ci.md`. It needs a `CI` section in the
  settings. If there is none, or the target cannot be resolved, ask the user for a report directory (`report=`) instead
  of guessing.

Say what you resolved (the report location, or repo, env, suite and run; say if a value is a default).

### 2. Pick the run and read the result

- **Local mode:** read `widgets/summary.json`. The report location is the run; give the report time if the file has one.
- **GitLab CI mode:** pick the run and its job status as in "Pick the run" in `references/gitlab-ci.md`. The result is
  the **run job's status**, not the pipeline's status.

If there are no failures (local: `failed` + `broken` is 0; CI: the run job is `success`), report one line (suite, env if
any, location or pipeline link, scenario count from `widgets/summary.json`) and stop. Otherwise continue.

### 3. Gather evidence

List the failed scenarios and build one record per scenario as described in `references/allure-report.md` ("Reading
failed scenarios"):

`{scenario, variant, status (failed|broken), history (status per earlier run, newest first), message, known (issue key
and status, if any), rerun (filled in step 4), verdict, confidence, evidence[]}`

Take the evidence checklist from `references/triage-rules.md`. If the settings define variants, compare the same
scenario across variants in the same run.

If the run failed but no failed scenarios are found (empty `data/categories.json`, or no report artifacts), the tests did
not run properly (build error, outage, timeout). Do not report a table. In CI mode read the end of the job log
(`references/gitlab-ci.md`, "Job log"); report "run failed without test failures" with the cause you find, and mark the
suite's result unconfirmed.

Known bugs: for each failed scenario look for a tracking issue as described in `references/allure-report.md` ("Known
bugs"). Use only what the settings define. Set `known` on the record when found. Add a line: `known + new = total
failed` where known is the number of scenarios with a match and new is the rest. If a tracker lookup fails, say so.

### 4. Read the rerun results

A rerun result is evidence for the hiccup check of the triage rules ("new failure, passes on the rerun"). The skill never
reruns anything; it reads what the CI already reran.

1. If the settings have a `Retest` section, follow it: it names where the rerun results are and how a failed scenario
   is matched to them. In GitLab CI mode the job and artifact lookups are in `references/gitlab-ci.md`, "Rerun results".
2. **No `Retest` section, no rerun results found, or the retest did not run:** give every record
   `rerun: unavailable (<why>)` and say so once in the report.
3. Otherwise set `rerun` on every record to one of: `not rerun`, `passed on rerun N`,
   `still failing after N rerun(s)`.

A scenario that is rerun although it is flaky, continuing or known gets a rerun result as evidence only; the verdict
follows the triage rules.

### 5. Classify

Apply `references/triage-rules.md` ("Decision order") to every record, in order. Each verdict must list its evidence
and a confidence level. Compare your own flaky/new-failure result with Allure's flags and report any disagreement.

### 6. Report

Write the report as in `references/report-format.md`. When the analyzed project is not the current directory (GitLab CI
mode with `repo=`), name the repo (the last path segment of the project) in front of the suite, so reports of several
repos can be told apart. Say what the rerun results showed (or why there were none), and what you could not check
(logging systems for ids found in logs, what was deployed to the environment). Do not file issues or post anywhere.
