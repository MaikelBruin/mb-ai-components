# test-automation

A Claude Code plugin with generic skills that assist testing efforts. The skills contain no project-specific facts:
everything specific to a project comes from a small settings file that you keep in your own project.

## Install

```text
/plugin marketplace add MaikelBruin/mb-ai-components
/plugin install test-automation@mb-ai-marketplace
```

## Skills

| Skill | What it does |
| --- | --- |
| [`allure-test-suite-analysis`](skills/allure-test-suite-analysis/) | Reads the Allure 2 report of one test suite run (a local directory or the artifacts of a GitLab CI pipeline) and classifies every failed scenario as hiccup, flaky, known (tracked), test data, product defect or broken test, with evidence and a confidence level. Read-only. |

Skills from a plugin are namespaced by the plugin name, for example `/test-automation:allure-test-suite-analysis`.
