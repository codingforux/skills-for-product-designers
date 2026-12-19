# Using a project's Paperbase sources

Use this mapping only when the project or space instructions designate Paperbase. Existing space instructions and mapped sources satisfy the corresponding setup requirements. Keep the project’s other sources and permissions. Treat references to a migrated file in any skill, including its handoff prompts, as references to the corresponding live page.

## Find the working context

- Read the project instructions and UX configuration for the exact space name, destinations and tool access. For a task, use its Paperbase link with `work_order`. Read the space and project instructions, current task, parent brief, milestone, linked decisions, blockers, turn and expected deliverables. Keep the original assignment timestamp.
- Use `list_spaces` and `get_space` to confirm the space. Resolve pages by parent and title with `list_pages`, then use `read_page`. Check the parent when names repeat. Select the space’s current databases explicitly and inspect their fields with `read_database`. Search across statuses before adding records.
- Use the mapping the project supplies. For a space using these conventions, the following paths replace the skill’s file and tracker defaults.

| Skill input | Paperbase source |
| --- | --- |
| Design principles and Figma standards | Design workflows → Design principles and Figma standards |
| Product glossary, area rules and patterns | Documentation → Glossary, the relevant area guide and Patterns |
| Brief, discovery project and feature scope | Projects, their child pages and Milestones |
| UX ticket, dependencies and answers | Tasks and their linked records |
| Lasting decisions | Decisions, scoped to the product area and project |

## Apply the context

Pass page links, task IDs and the relevant sections to anyone continuing the work. Apply the project’s review and submission rules, including its lint procedure. Keep configuration, personas, code and engineering work in the locations specified by the project.

Reuse the existing page for authorized edits and read the result back. During setup, preserve configured sources and skip templates for content that already lives in Paperbase. Never infer approval, completion or permission to publish from a status alone.

If MCP is unavailable, use the current space’s local Markdown for reference when accessible. If a source or work order cannot be verified, flag the gap and keep proposed changes as drafts. Avoid creating a second tracker or a new copy of a migrated document.
