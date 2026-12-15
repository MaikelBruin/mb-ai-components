# Reading an Allure report

Applies to every source. Layout verified on Allure 2.27 and 2.44 reports (Allure 2 JSON: `widgets/`, `data/`,
`history/`). Examples use paths relative to the report directory. How to fetch a file depends on the source:

- **Local directory:** Bash. A slice is `head -c <bytes> <file>` or `tail -c <bytes> <file>`; a whole small file is `cat`.
  Get a file's size with `wc -c <file>`.
- **GitLab CI artifacts:** `get_artifact_file` with `byte_offset` and `byte_limit` (`references/gitlab-ci.md`).

## Report files

- `widgets/summary.json`: counts (`failed`, `broken`, `passed`, `skipped`, `total`). Small.
- `widgets/categories.json`: counts only: `Product defects` (status `failed`) and `Test defects` (status `broken`).
  Unless the project defines custom categories, these two always add up to the failed total.
- `history/history-trend.json`: totals per earlier run (about 5 KB; read the first 3000 bytes for the latest runs).
- `data/categories.json`: the failed scenarios, see below.
- `data/test-cases/<uid>.json`: one scenario, see below.
- Do **not** read `data/suites.json` (158 KB for 130 scenarios) or `history/history.json` (100 KB+) in full.

## Reading failed scenarios

1. **List them:** `data/categories.json` (small). Failed scenarios grouped by category and then by failure message. Each
   has `uid`, `name`, `status`, `parameters`, `tags`, and Allure's own flags `flaky`, `newFailed`, `newPassed`,
   `newBroken`. The variant (tenant, country, ...), if the project has them, is given by the settings (for example the
   first element of `parameters`). Without variants in the settings, there is no variant.
2. **Per scenario, two reads of `data/test-cases/<uid>.json`** (the file is 15-60 KB; never read it whole):
   - first read bytes `0` to `3000`: gives `historyId`, `fullName` (source file and line), `statusMessage`, the top of
     `statusTrace`, and the file size (GitLab: `metadata.total_bytes`; local: `wc -c`);
   - second read of the **tail**: the last 8000 bytes. It holds `labels`, `links` (issue links), `extra.history`
     (earlier runs of this scenario, newest first, **at most 10 items**: `status`, `statusDetails`, `reportUrl`, `time`,
     plus `statistic` counts) and `parameterValues`. If `extra` is not in the tail, widen the window by 8000 bytes;
     stop at the start of the file.
3. **History semantics.** `extra.history` covers the previous runs of this suite's Allure history, which may include
   manual runs, not only scheduled ones. Reruns done by a CI retest step normally do not enter it (their results go to
   a separate report). With at most 10 items it may span less than 14 days. State this in the evidence ("based on the
   last N runs, oldest <run>"). If `extra.history` is empty or absent, there is no history. Only conclude "no history
   available" after reading the tail window; never conclude it from a truncated read.

There is no helper script: report content lands in your context and is not piped into one.

## Known bugs

Use only what the settings define. Evidence, in order of strength (a scenario is tracked if any of 0-2 applies; see the
triage-rules edge case on resolved issues and non-bug keys):

0. **The open-issue suite label** (if the settings name one). In `data/test-cases/<uid>.json` the `labels` section (in
   the tail read) has `{"name":"suite","value":"<label>"}`, also present as a tag `allure.label.suite:<label>`, when the
   scenario is marked as an open issue in its source. It gives no issue key; take the key from 1 or 2 and say "open
   issue, key unknown" if none is present.
1. **Issue links on the scenario.** In `data/test-cases/<uid>.json` the `links` section (in the tail read) can hold
   entries with `type: "issue"` and a tracker URL. Treat the key as a tracking bug (see the status caveat in the rules).
2. **Bare issue keys in `tags`** of the scenario in `data/categories.json`. These may be stories or tasks, not bugs.
3. **Tracker search** (if the settings give a query and the tools to run it): run the literal query from the settings
   and page through all results; match by a clear match of the issue summary to the scenario or failure. A weak match is
   "possible match", never `known (tracked)`. For a key found in a link or tag that is not in the search results, get
   its type and status with the tracker's get-issue tool. If the tracker answers as an anonymous user, or fails
   otherwise, say "known-bug lookup unavailable: <error>" in the report and use only 0-2, whose status you cannot see
   (report the key with status "unknown"). Never guess a status.
