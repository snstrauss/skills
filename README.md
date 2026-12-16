# Agent skills by Sush

## AI Hero

One shortcut for [Matt Pocock’s skills](https://github.com/mattpocock/skills).
Choose a workflow without memorizing the individual names. Your original skills
stay available and update independently. The menu was inspired by
[Impeccable](https://impeccable.style/). This is an unofficial wrapper.

### Install

With Node.js and pnpm installed, run the first command only if you need Matt’s
skills. Select the skills you want and use the same agents for both installs.

```sh
pnpx skills@latest add mattpocock/skills --global
pnpx skills@latest add snstrauss/skills --global --skill ai-hero
```

Start a fresh session. In Codex try the examples below. In Claude Code use
`/ai-hero`. In Cursor use the skill picker or ask for AI Hero by name.

- `$ai-hero` recommends next steps and shows a short menu.
- `$ai-hero grill a caching strategy` starts an interview.
- `$ai-hero grill --docs a caching strategy` also documents the decisions.
- `$ai-hero help should I prototype first?` gives advice.
- `$ai-hero all` lists installed Matt Pocock skills using the skills CLI lockfile.

See the [command map](skills/ai-hero/references/commands.md) for shortcuts.
Any installed upstream name works directly. The agent interprets requests
using Markdown instructions. No background service or copied upstream code is required.

## Create Skill Menu

Turn a suite into its own shortcut menu like AI Hero. Install the creator
from a checkout with `pnpx skills@latest add . --global --skill create-skill-menu`.
Once published, use `snstrauss/skills` in place of `.`.

In a fresh session, try one of these requests.

```text
$create-skill-menu mattpocock/skills
$create-skill-menu ./my-skills
$create-skill-menu using tdd, code-review, diagnosing-bugs
```

Review the proposed name, groups and shortcuts together. You can ask for
changes like “call it dev-kit and use check instead of review” before
confirming. The creator writes a standalone folder under `skills/` by default.

For example, a Dev Kit menu might offer these commands.

| Shortcut | Purpose |
|---|---|
| `tdd` | Build a feature one failing test at a time |
| `debug` | Isolate a bug |
| `check` | Review changes against project standards and intent |

Install the generated menu and its upstream skills in the same agent.
Use `$dev-kit` for recommendations, `$dev-kit check since main` for a direct
request, or `$dev-kit all` for the inventory. The creator is only needed
to generate or refresh the menu.
