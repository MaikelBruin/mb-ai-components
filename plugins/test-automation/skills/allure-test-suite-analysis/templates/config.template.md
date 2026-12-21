# Config for the `allure-test-suite-analysis` skill: <project name>

Copy this file to `.claude/allure-test-suite-analysis.config.md` in the project (or to
`.agents/allure-test-suite-analysis.config.md`, the agent-neutral location; `.claude/` wins if both exist) and fill it in. The skill reads it in
step 1 as plain text (it is prose, not parsed): keep the section titles, replace the placeholders, and delete notes in
angle brackets. **Every section is optional.** A missing section switches that one feature off; the fallback is given in
each section. If the whole file is missing, the skill uses the file given as `fallback-config=<path>`, if any, and
otherwise the built-in defaults. The first of these that exists is used completely (no merging), so a project config
must contain every section the project needs.

A fallback config shared by several projects can have a "Team defaults" part plus one entry per project, keyed by the
GitLab project path; say in its opening paragraph how to combine them.

## Defaults

- env: `<default env>`
- suite: `<default suite>`
<!-- Only used in GitLab CI mode. Fallback: the `default` of the `env-input` and `suite-input` inputs in
`.gitlab-ci.yml`. If both exist, this section wins. -->

## CI

<!-- Only needed for GitLab CI mode (no `report=<directory>`). Without this section the skill asks for a report
directory. Name patterns use `<env>` and `<suite>` as placeholders. -->

- gitlab-project: `<group/subgroup/repo>`  <!-- optional. Only needed if the `origin` remote path is not the GitLab
  project path (mirror, SSH alias). Fallback: derived from `git remote get-url origin`. -->
- ref: `<branch>`  <!-- the branch whose pipelines count as runs. Fallback: `main`. -->
- run-job: `<for example run-<env>-<suite>>`  <!-- the job that runs the tests; list more than one name if some suites
  use another (for example a UI suite). Its status is the result of the suite. -->
- report-job: `<job that publishes the Allure report>`
- report-path: `<directory of the report in that job's artifacts, for example allure/allure-report/>`
- env-input, suite-input: `<names of the spec:inputs in .gitlab-ci.yml>`  <!-- optional. Their `options` validate env
  and suite and their `default` is the fallback default. -->
- no-report-suites: `<suites without an Allure report>`  <!-- optional -->
- pipeline-name: `<for example "<env> | <suite>">`  <!-- optional. Lets the skill skip pipelines of other suites
  before reading their jobs. -->

## Variants

- Variants: `<variant1>`, `<variant2>`  <!-- what the same scenario runs for: tenants, countries, business units,
  browsers... Delete the section if the project has none; then there is no per-variant comparison and no `test data`
  verdict. -->
- Where the variant is in the Allure report: `<for example: the first element of the Allure parameters, such as
  ["tenant-a","Perm","Open"]; it is not among the tags>`.
- Scenarios without a variant: `<what to say, for example "variant unknown">`.

## Known bugs

- Open-issue suite label: `<for example openIssues<Env>, with the env capitalized, such as openIssuesStaging>`  <!--
  the Allure suite label that marks a scenario as a known open issue; it counts as tracking. Delete if none. -->
- Tracker: `<name, base URL for issue links>`.
- Query: `<literal query that lists the project's open bugs, for example JQL: project = KEY AND sprint = 12345>`  <!--
  all statuses. Fallback: no tracker search; the skill only uses the label, issue links and keys in tags. -->
- Tools: `<which MCP tools to use for the search and for getting one issue, and any that must not be used>`
- Notes: `<for example auto-created issues that are context only, or tag keys that are stories not bugs>`

## Retest

<!-- Only if the CI reruns failed scenarios itself and keeps the results in artifacts. Without this section there is no
rerun data and hiccups cannot be told apart from real failures. Describe: -->

- Retest job: `<name pattern of the job in the same pipeline, with <env> and <suite>>`
- Artifacts: `<files to read and what they contain: for example one file per pass listing the scenarios rerun, and
  one file with the scenarios that still fail after the last pass>`
- Matching: `<how a failed scenario is matched to an entry, for example by the feature path and line in fullName>`
- Not rerun: `<suites or scenarios the CI never reruns>`
- Rerun report job: `<optional: job with the Allure report of the rerun>`

## Examples seen in this project

<!-- Optional. A few past cases and how they were judged, to calibrate similar ones. Keep them short. -->
