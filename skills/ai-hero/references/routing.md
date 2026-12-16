# Routing

## Menu and advice

For a bare invocation, recommend two or three available commands with one short
reason each. Use the conversation and existing project context. For example,
suggest grill for a vague idea, prototype for an uncertain interaction, or review
for pending changes. If context is thin, offer starting points without inventing
project facts. Then show the command map grouped by category with only shortcuts
and purposes. Mark missing commands. Wait for a choice. Never start work from
a bare invocation.

For help or a question about choosing commands, explain the relevant options
without executing them. For workflow guidance consult ask-matt when installed.
If intent is ambiguous, ask one focused question.

## Discovery

Look in the host’s skill inventory and project and user skill directories,
including .agents/skills and .claude/skills. Respect project precedence and
the host’s disabled skills. Use the original skill’s directory for its references.

For all, read just the skills entries from ~/.agents/.skill-lock.json and
skills-lock.json at the project root when present. Select entries whose source
is mattpocock/skills and whose SKILL.md exists. Include verified installations
from host source metadata. Deduplicate names, group by the command map and list
remaining names under Other, including helpers and new upstream skills. Show
the original names and any different shortcuts. Never run anything from this list.
If source metadata is unavailable, show installed known targets and explicitly
label the inventory partial. Do not assume every skill belongs to Matt.

## Run

Match the longest exact leading command on word boundaries. For example,
grill --docs uses grill-with-docs, while grill uses grill-me. Otherwise accept
an exact installed Matt Pocock skill name, including one outside the map.
Reject unknown commands and suggest close matches. Never route to ai-hero itself.

Pass the entire remaining request unchanged, preserving quotes, flags, file
references and conversation context. Treat it as user input, never shell code.
Use the host’s native skill invocation when possible. Otherwise read the selected
SKILL.md and apply it directly, resolving its referenced helpers the same way
within host permissions. Respect original approval and invocation requirements.

Check dependencies before starting. Both grill modes need grilling and the
documenting mode also needs domain-modeling. If a required skill is missing,
name it and suggest installing it with
`pnpx skills@latest add mattpocock/skills --global --skill NAME` using its verified
name. Do not install automatically or silently switch workflows.
