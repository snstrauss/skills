# Design the menu

Choose a memorable suite-specific title and lowercase hyphenated slug (at most 64 characters). Avoid existing names. Scope the description to requests for this menu so it leaves individual skills discoverable.

Group by user intent or workflow stage. Prefer familiar verbs and keep short upstream names when clear. For related variants use a shared verb and a meaningful flag. For example, grill and grill --docs can share a prefix. Reserve help and all. No shortcut may shadow another skill's original name. For upstream names colliding with built-ins, provide an explicit "run <name>" route and document it. Check for collisions again.

Preview the title, slug, destination, source, grouped shortcuts with original targets and one-line purposes, help and all, hidden helpers, unavailable targets and dependencies. Explain non-obvious choices briefly. Show an example recommendation grounded in project evidence. Invite edits or confirmation together.

For generation, fill rows with one line per route and one per remaining suite member (use — for no shortcut). Include source per member for mixed suites. Include required transitive dependencies, verified installation hints and concrete recommendation cues. Use “None” where appropriate. Keep optional integrations out of required dependencies. Write a 25–64 character UI summary.
