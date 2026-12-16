# Create Skill Menu

Turn a suite into its own shortcut menu like [AI Hero](../ai-hero/README.md).
Create Skill Menu was inspired by [Impeccable](https://impeccable.style/).

## Install

From the repository root, run `pnpx skills@latest add . --global --skill create-skill-menu`.
Once published, use `snstrauss/skills` in place of `.`.

## Usage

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
