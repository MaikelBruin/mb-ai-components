# mb-ai-components

[![Validate plugins](https://github.com/MaikelBruin/mb-ai-components/actions/workflows/validate-plugins.yml/badge.svg)](https://github.com/MaikelBruin/mb-ai-components/actions/workflows/validate-plugins.yml)

A collection of generic, reusable AI components: skills, plugins and more. They are packaged as
[Claude Code](https://claude.com/claude-code) plugins and distributed through the `mb-ai-marketplace` plugin
marketplace, but the skills themselves follow the open [Agent Skills](https://agentskills.io) format and also work in
other AI agents (see [Using the skills with other agents](#using-the-skills-with-other-agents)). The components contain no project-specific facts:
everything specific to a project (names, CI jobs, issue tracker, ...) comes from a small settings file that you keep in
your own project.

Use the components as they are, or treat this repo as a reference for writing your own.

## Plugins

| Plugin | What it contains |
| --- | --- |
| [`test-automation`](plugins/test-automation/) | Skills that assist testing efforts. [`allure-test-suite-analysis`](plugins/test-automation/skills/allure-test-suite-analysis/) reads the Allure 2 report of one test suite run (a local directory or the artifacts of a GitLab CI pipeline) and classifies every failed scenario as hiccup, flaky, known (tracked), test data, product defect or broken test, with evidence and a confidence level. Read-only. |

Each plugin has its own `README.md`, and each skill has a `README.md` with prerequisites, settings and a first-run
checklist.

## Suggested skills

Third-party skills worth installing alongside these components, for example from the [skills.sh](https://skills.sh)
directory. They are not copied into this repo: the marketplace entries point to the upstream repositories, so you always
get the upstream version, under the upstream license.

| Skill set | What it contains | Claude Code | Other agents |
| --- | --- | --- | --- |
| [`superpowers`](https://github.com/obra/superpowers) (MIT) | Core skills library: brainstorming, writing and executing plans, test-driven development, systematic debugging, code review, git worktrees. | `/plugin install superpowers@mb-ai-marketplace` | `npx skills add obra/superpowers` |

To suggest another one: add an entry with a `github` source to `.claude-plugin/marketplace.json` (see "Adding a
suggested skill" below) and a row to this table.

## Installing

Add the marketplace once, then install the plugins you want:

```text
/plugin marketplace add MaikelBruin/mb-ai-components
/plugin install test-automation@mb-ai-marketplace
```

Update later with `/plugin marketplace update mb-ai-marketplace`.

Then configure the skills for your project: most skills read a settings file from your project's `.claude/` directory.
The skill's `README.md` and its `templates/` folder explain which one.

### Installing a single skill without the plugin

A skill is a folder containing a `SKILL.md`. You can also copy one skill folder to `~/.claude/skills/` (all your
projects) or `<project>/.claude/skills/` (one project, can be committed) and restart Claude Code. Install a skill in one
place only, otherwise it is registered twice.

## Using the skills with other agents

The plugin and marketplace files (`.claude-plugin/`) are Claude Code-only, but each skill folder is a plain
[Agent Skills](https://agentskills.io) skill: a `SKILL.md` with `name` and `description` front matter, plus
`references/` and `templates/` that it loads when needed. Agents that support Agent Skills can use it as it is:

1. Copy the skill folder (for example `plugins/test-automation/skills/allure-test-suite-analysis/`) into the skills
   directory of your agent, at user level or in your project. Examples: `.agents/skills/` (OpenAI Codex),
   `.github/skills/` (GitHub Copilot), `.gemini/skills/` (Gemini CLI), `.cursor/skills/` (Cursor). Check your agent's
   documentation for the current location.
2. Invoke it by name (`allure-test-suite-analysis`) or let the agent pick it up from its description, as that agent
   does for skills.
3. Put the skill's settings file in `.agents/` instead of `.claude/` if you prefer an agent-neutral location; the
   skills look in both (see each skill's `README.md`).

An agent without skills support can still follow a skill: point it at the `SKILL.md`, for example from your project's
`AGENTS.md` ("To analyze an Allure report, follow `<path>/SKILL.md`").

Skills are written to be agent-neutral. Where a step names a Claude Code tool (such as ToolSearch), other agents use
their own equivalent.

## Using a skill

Skills are invoked by name as a slash command, or Claude picks them up when your request matches the skill's
description. Skills installed through a plugin are namespaced by the plugin name:

```text
/test-automation:allure-test-suite-analysis report=./allure-report
```

See the skill's `README.md` for its arguments and modes.

## Repository layout

```text
.claude-plugin/
  marketplace.json      the mb-ai-marketplace catalog: lists every plugin in plugins/
plugins/
  <plugin-name>/
    .claude-plugin/
      plugin.json       plugin manifest (name, version, description)
    README.md           what the plugin contains and how to install it
    skills/
      <skill-name>/
        SKILL.md        what Claude follows when the skill runs (front matter: name, description)
        README.md       for humans: what it does, prerequisites, adopting it for a new project
        references/     detail files that SKILL.md loads only when needed
        templates/      starting points for the settings file a project fills in
```

A plugin can also hold `agents/`, `commands/`, `hooks/` and an `.mcp.json`, next to `skills/`.

## Adding a skill

1. Pick the plugin it belongs to, or add a new one (see below). Create
   `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`. The folder name must equal the `name` in the front matter.
2. Write the front matter. The `description` decides when Claude uses the skill, so say *when* to use it, not only what
   it does:

   ```markdown
   ---
   name: my-skill
   description: Use when asked to <situation>. Arguments, all optional - <arg> ...
   ---
   ```

3. Keep the skill generic. Put project facts in a settings file with a template under `templates/`, never in the skill.
   Keep it agent-neutral too: describe what to do, not which Claude Code tool to call, and read the settings file from
   `.claude/` and `.agents/`.
4. Move bulky detail into `references/` and point to it from `SKILL.md`.
5. Add a `README.md` for the skill: what it does, prerequisites (tools, MCP servers), settings, what is and is not
   verified.
6. List the skill in the plugin's `README.md` and bump the `version` in its `plugin.json`.

## Adding a suggested skill

1. Check that the upstream repo is a Claude Code plugin (it has `.claude-plugin/plugin.json`) and that its license
   allows use. Find the skills.sh install command on its [skills.sh](https://skills.sh) page.
2. Add an entry to `.claude-plugin/marketplace.json` that points to the upstream repo, without a `version` (the
   upstream `plugin.json` decides it):

   ```json
   {
     "name": "superpowers",
     "source": { "source": "github", "repo": "obra/superpowers" },
     "description": "Suggested, third-party (obra/superpowers, MIT): ...",
     "category": "development",
     "homepage": "https://github.com/obra/superpowers"
   }
   ```

3. Add a row to the "Suggested skills" table in this README.
4. Check the result with `claude plugin validate --strict .`.

## Adding a plugin

1. Create `plugins/<plugin-name>/.claude-plugin/plugin.json` with at least a `name`, and a `README.md`.
2. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/<plugin-name>"`.
3. Add the plugin to the table in this README.
4. Check the result with `claude plugin validate .`.

Contributions are welcome: open an issue or a pull request.

## License

[GNU General Public License v3.0](LICENSE)
