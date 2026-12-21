# claude-plugin-submission-test
Original task-planning test plugin for Claude

## Task Checklist

A minimal, original Claude plugin with one skill: turn a task into a short
Markdown checklist. It plans only; it does not execute the task. No hooks, mods,
integrations, external services, credentials, or additional dependencies.

## Try it in Claude Code

With Claude Code installed, clone this repository and run from its root:

```shell
claude --plugin-dir .
```

Then invoke the namespaced skill:

```text
/task-checklist:plan-task Prepare a small personal website for launch
```

The skill returns a short goal and typically 3-5 unchecked action items, ending
with an outcome check. It can also be selected when you ask Claude for a simple
task checklist. Without a task in the arguments or conversation, it asks for one.
The host Claude application still processes your prompt under its own settings.

## Plugin source

```text
.claude-plugin/plugin.json
skills/plan-task/SKILL.md
README.md
```

For a directory submission, use:

- Repository: https://github.com/namkh05/claude-plugin-submission-test
- Branch: `main`
- Plugin path: leave blank (the plugin is at the repository root).

This repository supplies plugin source, not a marketplace catalog. Directory
submission, review, and approval are separate steps and are not implied here.

## Validation and reference

The manifest and skill use Claude's conventional plugin layout and metadata:

- [Official plugin manifest reference](https://code.claude.com/docs/en/plugins-reference)
- [Official skill documentation](https://code.claude.com/docs/en/skills)

With Claude Code installed, validate from the repository root:

```shell
claude plugin validate .
```
