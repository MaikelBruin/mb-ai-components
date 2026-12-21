# GitLab CI mode

How to find the run of a suite in GitLab CI and read its Allure report from job artifacts. Job names, artifact paths and
the retest layout are **not** fixed by this skill: they come from the `CI` and `Retest` sections of the settings
(`templates/config.template.md`). Without a `CI` section this mode cannot work: ask the user for a report directory.

## Tools and rules

GitLab MCP tools (schemas usually deferred: load them first, in Claude Code with ToolSearch; other agents may name these tools differently): `mcp__GitLab__list_pipelines`, `get_pipeline`,
`get_job`, `get_artifact_file`, `list_commits`, `get_repository_file`, `get_project`. Names are those of the GitLab MCP
server; adapt them if yours differs. `get_pipeline` and `get_job` take `include` as a JSON **array** with one item
(`["jobs"]`, `["artifacts"]`, `["log"]`); `get_artifact_file` takes `project_id`, `job_id`, `artifact_path`,
`byte_offset`, `byte_limit` (at most 1 MB per call).

- The result of a suite is the **job status** of its run job, never the pipeline status: run jobs are often
  `allow_failure: true`, so a pipeline can be `success` while the tests `failed`.
- Do not read GitLab Pages URLs (they need a login). Use job artifacts. Artifacts expire (often after about 14 days).
- Only read. Never create, retry, cancel or update a pipeline (no `save_pipeline`).

## Resolve the target

Arguments: `[env] [suite] [pipeline-id] [repo=<GitLab project path>]`.

**Which repo.**

- With `repo=<path>`: that GitLab project, whatever the current checkout is. Read its files from GitLab, ref `ref` of the
  settings (default `main`), with `get_repository_file`: `.gitlab-ci.yml` (only the top, `limit: 60`, which holds
  `spec:inputs`) and the config (`.claude/allure-test-suite-analysis.config.md`, else
  `.agents/allure-test-suite-analysis.config.md`; a missing file is not an error). The project web URL comes from `get_project`.
- Without `repo=`: the repo of the current checkout. The GitLab project path is `gitlab-project` from the settings if it
  has one, otherwise the `origin` remote without host and `.git` (`git remote get-url origin`); if GitLab says the
  project does not exist, ask the user for the path. Read `.gitlab-ci.yml` and the config from the checkout.

**Which settings.** The repo's own config, else `fallback-config=` (SKILL.md step 1). The `CI` section of the settings
holds (all patterns use `<env>` and `<suite>` placeholders):

| Key | Meaning |
| --- | --- |
| `ref` | branch whose pipelines count as runs (default `main`) |
| `run-job` | name pattern of the job that runs the tests; a list if some suites use another name |
| `report-job` | name of the job that publishes the Allure report |
| `report-path` | directory of the report inside that job's artifacts |
| `env-input`, `suite-input` | names of the `spec:inputs` of `.gitlab-ci.yml` whose `options` list the valid values and whose `default` is the fallback default |
| `no-report-suites` | suite names that have no Allure report (never analyzed) |
| `pipeline-name` | pattern of the pipeline `name`, if the project sets one |

**Target.** A purely numeric argument is a pipeline id. If `env-input` is set, an argument that is one of its `options`
is the environment and any other argument (without `=`) is the suite; otherwise the first non-numeric argument is the
environment and the second the suite. Defaults: the `Defaults` section of the settings, else the `default` of the inputs.
If both give a default, the settings win.

Validate env and suite against the `options` of the inputs if `env-input`/`suite-input` are set. Stop and say so if
either is not an option or the suite is in `no-report-suites`. Check that the `run-job` and `report-job` jobs exist in
the pipeline you pick; if the project's jobs are named differently, stop and say what differs (README, "Assumptions about
the repo").

## Pick the run

The suite's **run job** is the `run-job` pattern with env and suite filled in (use whichever of the listed names exists
in the pipeline).

If the user gave a pipeline id, use that pipeline and say so in the report. Only the suite that pipeline contains is
checked.

Otherwise: `list_pipelines` on `ref` newest first (`per_page: 20`, no `source` filter, schedule and push pipelines both
count) and read their jobs (`get_pipeline` with `include: ["jobs"]`) until you find the first **finished** pipeline that
has the suite's run job. If the settings give a `pipeline-name` pattern, `list_pipelines` returns a `name` per pipeline
(`null` when it has none; there is no name filter): skip pipelines whose name shows another env or suite before reading
jobs, but treat that only as a way to skip candidates, the run job is the proof. **A pipeline only counts for a suite if
it contains that suite's run job**; whatever its source (schedule, push, web, api, pipeline), a pipeline on `ref`
without that job is ignored for that suite, and so is every pipeline on another branch (a scheduled pipeline often
holds one suite and a push pipeline the default suite, so expect to read several). Skip pipelines that are running,
pending or cancelled. If the newest pipeline with that job is still running, check the previous finished one and say in
the report that a newer run is not finished yet. If no finished run has the job (not found, or artifacts expired), say
so; do not report the suite green.

Read the run job's status (`success` means green, see SKILL.md step 2).

In the report always give the run's pipeline source, time and commit. Compare the run's commit with the newest commits
on `ref` (`list_commits` with `ref_name`, `first: 20`; count the commits listed before the run's commit): if `ref` has
newer commits, say "this run predates N newer commits on <ref>" so a fixed failure is not presented as current. Also
mention, in one line, the newest pipeline on any other branch if it is newer than the run you used (it is not checked).

## Reading the report

Report files are in the artifacts of the **`report-job`** job of the same pipeline (`get_job` with
`include: ["artifacts"]` lists them; `get_artifact_file` with that job's id and `<report-path>/<file>`). The run job
has the status and the log. Not every suite has an Allure report. Layout and what to read:
`references/allure-report.md`.

## Rerun results

Only if the settings have a `Retest` section. It says which job holds the rerun results (a name pattern, in the same
pipeline), which artifacts to read, how to tell "passed" from "still failing", and how a failed scenario is matched to
an entry (typically by `fullName` or `historyId` from `data/test-cases/<uid>.json`). Follow it. General rules:

- No retest job in the pipeline (a pipeline from before the stage existed, or a suite without one), or a retest job that
  is `skipped`, `canceled` or `created`: no rerun data, `rerun: unavailable (<why>)` for every record.
- Retest job `success` or `failed`: read the artifacts the settings name. If they show nothing was rerun, read the end
  of the retest job's log for the reason (see "Job log") and report it. Retest jobs are often `allow_failure`: read the
  job, not the pipeline.
- If the settings name a job with the report of the rerun, read only its `data/categories.json` (same layout as the
  report, no history and no useful `flaky`/`newFailed` flags) to see whether a still-failing scenario fails with the
  same message; a different message is evidence. The rerun status of a scenario itself comes from the retest artifacts.
- Artifacts of the retest job expire like the others.

## Job log

`get_job` with `include: ["log"]` returns at most 512000 bytes per call and a log can be about 2 MB. Never read it all.
Use it only for the cause of a failure that the test-case `statusTrace` does not explain, when the run failed without
test failures, or for the reason a retest did nothing. Read the end first: request a large `byte_offset` (start with
1500000, and lower it if the result is empty) and `byte_limit: 100000`.
