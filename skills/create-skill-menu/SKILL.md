---
name: create-skill-menu
description: "Create or refresh a standalone menu skill with shortcuts and recommendations for a suite of skills from GitHub, a local folder, or a selection of installed skills."
---

# Create Skill Menu

1. Identify the suite using [discovery](references/discovery.md). If no source is apparent, ask for a repository, directory or skill names.
2. Follow [menu design](references/menu-design.md). Present one complete preview and wait for confirmation or edits before writing. Revise the preview when requested.
3. Generate under `skills/<slug>/` in the current project unless directed elsewhere. Read all four files in [templates](assets/templates/). Render SKILL.md at the root, commands.md and routing.md under references/, and openai.yaml under agents/. Strip .template and replace every double-brace field with the agreed content. Escape YAML strings and Markdown table cells. Keep the output self-contained.
4. Check frontmatter, metadata, relative links, unique routes, dependency names and unresolved fields. Run skill-creator's quick_validate.py if available. Walk through a bare invocation, a shortcut with quoted arguments, an original name, a missing dependency and an unknown command without running upstream actions. Fix issues before handing off.
5. Report the destination, example invocation, missing prerequisites and checks performed. Do not install, publish or change upstream skills as part of generation.
