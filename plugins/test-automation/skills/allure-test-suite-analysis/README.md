# allure-test-suite-analysis: adoption guide

For whoever (a person or an AI agent) sets this skill up for a project. `SKILL.md` is what the skill
follows when it runs; this file is about **using it on a new project**.

## What it does

Takes one run of one test suite, reads its Allure 2 report, classifies every failed scenario (`hiccup`, `flaky`,
`known (tracked)`, `test data`, `product defect`, `broken test`) with evidence and a confidence level, and writes a
report. Optionally it reads the results of the CI's own retest step (to tell hiccups from real failures) and looks
failures up in an issue tracker. It only reads: it creates, retries and cancels nothing.

## Modes

| Mode | Call | Needs |
| --- | --- | --- |
| Local report | `/allure-test-suite-analysis report=<directory>` | an Allure 2 report directory on disk (`widgets/summary.json`, `data/categories.json`, ...). Works for any CI: download or generate the report first. |
| GitLab CI | `/allure-test-suite-analysis [env] [suite] [pipeline-id] [repo=<GitLab project path>]` | the GitLab MCP, and a `CI` section in the settings that names the project's jobs (`references/gitlab-ci.md`) |

Add `fallback-config=<path>` to either to supply settings for a project that has no config of its own.

## Where it lives

The skill lives in `plugins/test-automation/skills/allure-test-suite-analysis/` of this repo and ships with the
`test-automation` plugin of the `mb-ai-marketplace` marketplace. Install it as a plugin:

```text
/plugin marketplace add MaikelBruin/mb-ai-components
/plugin install test-automation@mb-ai-marketplace
```

Installed as a plugin, its name is **`test-automation:allure-test-suite-analysis`**: that is the slash command and the
name a wrapper skill must pass to the Skill tool. You can also copy the folder to `~/.claude/skills/` (all projects) or
to a project's `.claude/skills/` and restart Claude Code; then the name is plain `allure-test-suite-analysis`.

**Other agents.** The skill is a plain [Agent Skills](https://agentskills.io) folder, so agents that support that
format (for example OpenAI Codex, GitHub Copilot, Gemini CLI, Cursor) can use it: copy the folder into the agent's
skills directory. Where `SKILL.md` names a Claude Code tool (ToolSearch), use the agent's own equivalent. The MCP tool
names below (`mcp__GitLab__...`) are how Claude Code names them; other agents may name the same tools differently.

## Settings

All project facts live in a settings file, never in the skill. Its sections (all optional) are in
`templates/config.template.md`: defaults, CI (job names and artifact paths), variants, known bugs (tracker), retest.

Which file is used, first match wins and files are never merged:

1. `.claude/allure-test-suite-analysis.config.md` of the analyzed project, or if that does not exist
   `.agents/allure-test-suite-analysis.config.md` (the agent-neutral location). Looked up in the current directory in
   local mode, and on the project's `ref` branch on GitLab in GitLab CI mode.
2. The file passed as `fallback-config=<path>`.
3. The built-in defaults: no variants, no tracker lookup, no open-issue label, no rerun data.

The report mentions the settings only when the project's own config was used.

## Prerequisites

| Need | Details |
| --- | --- |
| Bash or file access | local mode; also `git remote get-url origin` when GitLab CI mode has no `repo=`. |
| GitLab MCP (GitLab CI mode) | tools `mcp__GitLab__list_pipelines`, `get_pipeline`, `get_job`, `get_artifact_file`, `list_commits`, `get_repository_file`, `get_project`. It must be authenticated and allowed to read pipelines and artifacts of every project you analyze. |
| Tracker tools (optional) | whatever the settings name, for example a Jira MCP with a search and a get-issue tool. Must be authenticated: a server that shows as connected can still run as an anonymous user. Without a tracker the skill still works and reports statuses as unknown. |

MCP tools are often *deferred*: their schemas are not loaded until you load them with ToolSearch
(`select:mcp__GitLab__list_pipelines,mcp__GitLab__get_pipeline,...`). Do that before the first call. Check connections
with `/mcp`. Other agents have their own way to list and load MCP tools.

## Assumptions about the project (check them on a new project)

| Assumption | Used for | If it does not hold |
| --- | --- | --- |
| the report is Allure 2 JSON: `widgets/`, `data/`, `history/` | all evidence | stop: no report to analyze (Allure 3 and other formats are not supported) |
| `data/test-cases/<uid>.json` has `labels`, `links`, `extra.history` at its end | history, known bugs | verify first (see checklist) |
| GitLab CI mode: a `CI` section names the run job, report job and report path | finding the run and its status | ask for a local report directory instead |
| GitLab CI mode: the run job's status is the suite's result (often `allow_failure: true`, so the pipeline status is not) | finding the result | stop and tell the user |
| GitLab CI mode: runs of interest are on the settings' `ref` (default `main`) | picking the run | set `ref` |
| GitLab CI mode: the origin remote path equals the GitLab project path (only without `repo=`) | GitLab calls | set `gitlab-project` in the settings, or pass `repo=` |
| a `Retest` section describes where the CI keeps rerun results | the rerun result of each failed scenario (hiccup check) | no rerun data: the analysis still works, hiccups cannot be told apart from real failures, and the report says so |
| artifacts are kept for a limited time (often about 14 days) | history window | none needed; history older than the artifacts is simply absent |

## Set it up for a new project

1. Install the skill (see "Where it lives"). Install it in one place only (user level or project level), so it is
   not registered twice.
2. Copy `templates/config.template.md` to `.claude/allure-test-suite-analysis.config.md` (or
   `.agents/allure-test-suite-analysis.config.md`) and fill in the sections the
   project needs. The templates are in this skill's folder: `plugins/test-automation/skills/allure-test-suite-analysis/templates/` in this
   repo (the base directory is printed when the skill loads). Ask the project owner for what you cannot see (tracker
   query, variants, open-issue label).
3. For GitLab CI mode, merge the config to the project's `ref` branch (a remote analysis with `repo=` reads it from
   there).
4. Add a pointer to the skill and the config in the project's `CLAUDE.md` or `AGENTS.md`.
5. Run the first-run checklist below.

## First-run checklist (do this before trusting a verdict on a new project)

1. Run the skill on a run you know is green. Expected: one line with the location or run link and the scenario count.
   In GitLab CI mode this proves job-name matching, artifact reading and `summary.json`.
2. Run it on a run with known failures (in GitLab CI mode pass the id of a finished pipeline that has failures). Check
   that: failed scenarios are listed from `data/categories.json`; the test-case tail read returns `extra.history`,
   `links` and `labels`; the variant (if any) is found where the settings say; the tracker search works (or says clearly
   that it is unavailable).
3. Confirm the open-issue label (if the settings name one) really appears in `labels` of a marked scenario.
4. If the settings have a `Retest` section, run it on a pipeline that has failures and a retest job. Check that the
   rerun artifacts are read, that every failed scenario matches an entry, and that the verdicts use the rerun result.
   Also try a pipeline without a retest job: the report must say there is no rerun data.
5. Tell the user what was and was not verified.

## What is verified and what is not

Verified on Cucumber/Allure frameworks: the green path; failure analysis on Allure 2.27 and 2.44 reports;
classification into hiccup / continuing / known; the tracker lookup through a Jira MCP; reading a CI retest stage's
artifacts and matching failed scenarios to them.

**Not verified:** local mode (`report=`) end to end on a downloaded report; the generic settings (`CI`, `Retest`) on a
project other than those frameworks; reruns of more than one pass; suites that run on a selenium job; Allure 3 reports.

## Constants: generic or tunable

| Constant | Value | Notes |
| --- | --- | --- |
| flaky window | 14 days, failed at least twice with a pass in between | change only deliberately: it is part of every project's expectation of "flaky" |
| continuing failure | 2 or more consecutive failed runs | same |
| history items per scenario | at most 10 | Allure's limit, not tunable |
| log read | up to 512000 bytes per call, start near offset 1500000 | tool limit and a guess for a ~2 MB log; lower the offset if the result is empty |
| Allure categories | `Product defects` = failed, `Test defects` = broken | Allure defaults |

## Never change (safety rules)

`failed` and `broken` both count as failures; in GitLab CI mode the run job's status, not the pipeline status, is the
result; the skill only reads (it never creates, retries, cancels or updates a pipeline, and never sets a prod
confirmation variable); no tracker writes or chat posts; no GitLab Pages URLs; never present a guess as certain.
