# mb-ai-skills

A collection of generic, reusable AI skills for [Claude Code](https://claude.com/claude-code), focused on assisting
testing efforts. The skills contain no project-specific facts: everything specific to a project (names, CI jobs, issue
tracker, ...) comes from a small settings file that you keep in your own project.

Use the skills as they are, or treat this repo as a reference for writing your own.

## Skills

| Skill | What it does |
| --- | --- |
| [`allure-test-suite-analysis`](skills/allure-test-suite-analysis/) | Reads the Allure 2 report of one test suite run (a local directory or the artifacts of a GitLab CI pipeline) and classifies every failed scenario as hiccup, flaky, known (tracked), test data, product defect or broken test, with evidence and a confidence level. Read-only. |

Each skill has its own `README.md` with prerequisites, settings and a first-run checklist.

## Installing a skill

A skill is a folder containing a `SKILL.md`. Claude Code finds skills in these places:

| Scope | Location |
| --- | --- |
| All your projects | `~/.claude/skills/<skill-name>/` |
| One project (can be committed so the whole team gets it) | `<project>/.claude/skills/<skill-name>/` |

Install a skill by copying its folder from `skills/` to one of those locations. Install it in one place only, otherwise
it is registered twice.

```bash
git clone https://github.com/MaikelBruin/mb-ai-skills.git
cd mb-ai-skills

# for all your projects
mkdir -p ~/.claude/skills
cp -r skills/allure-test-suite-analysis ~/.claude/skills/

# or for one project
mkdir -p <project>/.claude/skills
cp -r skills/allure-test-suite-analysis <project>/.claude/skills/
```

Restart Claude Code afterwards. To receive updates, `git pull` in your clone and copy the folder again. Or, if you
prefer, link the folder instead of copying it (on Windows, creating symlinks needs Developer Mode or an elevated shell).

Then configure the skill for your project: most skills read a settings file from your project's `.claude/` directory.
The skill's `README.md` and its `templates/` folder explain which one.

## Using a skill

Skills are invoked by name as a slash command, or Claude picks them up when your request matches the skill's
description.

```text
/allure-test-suite-analysis report=./allure-report
```

See the skill's `README.md` for its arguments and modes.

## Repository layout

```text
skills/
  <skill-name>/
    SKILL.md          what Claude follows when the skill runs (front matter: name, description)
    README.md         for humans: what it does, prerequisites, adopting it for a new project
    references/       detail files that SKILL.md loads only when needed
    templates/        starting points for the settings file a project fills in
```

Only `SKILL.md` is required. The rest keeps `SKILL.md` short and the skill easy to adopt.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`. The folder name must equal the `name` in the front matter.
2. Write the front matter. The `description` decides when Claude uses the skill, so say *when* to use it, not only what
   it does:

   ```markdown
   ---
   name: my-skill
   description: Use when asked to <situation>. Arguments, all optional - <arg> ...
   ---
   ```

3. Keep the skill generic. Put project facts in a settings file with a template under `templates/`, never in the skill.
4. Move bulky detail into `references/` and point to it from `SKILL.md`.
5. Add a `README.md` for the skill: what it does, prerequisites (tools, MCP servers), settings, what is and is not
   verified.
6. Add the skill to the table in this README.

Contributions are welcome: open an issue or a pull request.

## License

[GNU General Public License v3.0](LICENSE)
