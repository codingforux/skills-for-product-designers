# skills-for-product-designers

## 0.9.2

- `FIGMA_MCP_FINDINGS.md` is retired. figma-mcp no longer reads it, agent-retro no longer suggests Figma MCP lessons for it, wrap-up-figma-file no longer looks there for a bridge, and setup-codingforux-skills no longer ships the starter. A copy already in your UX folder is no longer read: delete it, or keep any lesson you still need in your own docs.

## 0.9.1

- to-ux-questionnaire writes a shorter, scannable questionnaire: a one-line purpose, short one-line questions and one-line _why this matters_ notes, with no paragraphs. The "How to answer" section is gone, and a deadline, when you give one, sits in the From/To line.
- The Context section is now opt-in. The skill asks whether to include it (default no) instead of asking how much the recipients already know.

## 0.9.0

- Page layout is set up from the first page, not only at wrap-up. The `FIGMA_STANDARDS.md` starter has a new **File organization** section, the one place the layout lives: a cover, then one page per flow named `<Seam> / <Flow>`, each seam followed by `💡 <Seam> / Future state` (only when it has something on it) and `🧩 <Seam> components`, with `---` dividers between seams; then `🧩 Shared components`, `📐 Patterns`, `🗄️ Archive / <Seam>` and `🗄️ Archive / Retired components`. Component mains live only on 🧩 pages.
- **Future state** is new: designs that aren't current and aren't scheduled, each section labelled with why it's there and when it might ship. Specs, builds and reviews ignore it, like the Archive.
- implement-ux-brief still gives each ticket its own working page while agents design, then, after your go on the last pass, moves the frames onto their flow pages and the new mains onto 🧩 pages.
- explore-variants names its page `<Seam> / <Flow> variants`, then archives the losers to `🗄️ Archive / <Seam>`, or Future state for an idea you want to keep.
- wrap-up-figma-file checks the file against File organization and fixes what drifted, instead of keeping its own copy of the layout. It asks what was deferred, so that work goes to Future state.
- ux-review checks the page each frame sits on and skips Future state and Archive pages; handoff-to-matt-pocock-skills leaves them out of the handoff.
- **To update**: copy the File organization section from the `FIGMA_STANDARDS.md` starter into your own `FIGMA_STANDARDS.md` (wrap-up offers to do it), or re-run `/setup-codingforux-skills`.

## 0.8.0

- New skill, `/discovery`, for your own questions, where nobody handed you a PRD: a hunch to check, coworkers or customers to interview, competitors or Mobbin to scan. Adapted from Matt Pocock's `wayfinder`. It charts the question as a **map** on your tracker, whose child tickets are questions: research, pattern scan, interview, task, sketch or grilling. Research and pattern scans run on their own in subagents; the rest you work one per session. Wrap-up writes a **readout** for the people who will act on it, with each finding's evidence and strength, and hands off to `/to-ux-brief` when the answer is a brief. Doc updates you put off, such as persona changes, are listed in the readout to apply later.
- Each finding is its ticket's closing comment; only the readout is saved to the repo, in a `research/` folder. People stay anonymous: participants are a code and a role, and transcripts, recordings and customer records stay out of the tracker and the repo.
- One new label, `ux-discovery`, for the map. Add it to your `labels.md` and your tracker, and add a `Research` line to your `config.md` (the templates show both), or re-run `/setup-codingforux-skills`.
- to-ux-brief and to-ux-questionnaire accept a discovery map where they took a PRD or a brief, and ask-codingforux routes to `/discovery`.

## 0.7.3

- to-ux-tickets groups the tickets into **passes**, each ending with your review, and recommends where the reviews go ("review after 2 and 8"), for example after the happy path or after a ticket that sets a new component or layout later tickets copy. You approve the checkpoints with the rest of the breakdown. Each ticket gets a Pass section, and only pass 1's tickets are labelled `ready-for-ux-agent`; later passes wait without a ready label.
- implement-ux-brief works one pass at a time. Each ticket moves to `ready-for-designer-review` as soon as its UX agent finishes, and at the end of the pass it runs ux-review on that pass, fixes the hard violations and stops for you. Close the tickets you approve, then say go or run `/implement-ux-brief` again: it labels the next pass and carries on. Tickets published before passes run as two: the happy path alone, then the rest.

## 0.7.2

- figma-mcp no longer repeats what Figma's own skills now cover. Reading by node, batching writes and reading back after the last write are gone: Figma's `figma-use` skill handles them, and its rule (return what changed from the write itself) replaces the read-back, which cost an extra call. What stays is what Figma leaves to your team: account, call budget, scope, and never publishing the library.
- The budget step points to Figma's rate limits page for your seat's numbers and the tools Figma exempts, and is skipped when the job runs through a desktop bridge plugin, which is outside the limit.

## 0.7.1

- wrap-up-figma-file asks which model to use for each kind of subagent (inventory, tidy, build, pattern, check) before it starts, recommending a fast model for reading and checking and the most capable one for building components.

## 0.7.0

- New skill, `/wrap-up-figma-file`, for when a project ships and its Figma file holds everything. It reads the whole file, then plans a **tidy** (a cover, the shipped work split into pages along the seams you choose (by flow, by product area, by platform) with every state side by side, a 🧩 components page per seam for what only it uses and 🧩 Shared components for the rest, a patterns page, an archive that keeps why each idea lost) and a **harvest** of **components** (which repeated builds and detached instances become components, and how to build each: variants, properties or, only when the frames prove they're needed, tightly limited slots) and **patterns** (the recurring ways the product solves a problem, like an empty state or confirming a delete: which version wins, documented with one reference example, and built as a component too when its shell is the same every time, like a form with a slot for its fields). It walks you through every decision, asks you to save a version in Figma, then applies what you approved. Subagents do the page reads and the Figma writes, one page or component each, so a big file doesn't bloat the main session. Components that belong in the shared library come back as proposals for its owner, and the patterns and decisions the project made come back as proposed design system entries.
- ask-codingforux routes to it after a project ships.

## 0.6.0

- `figma-writes` is now `figma-mcp`, the playbook for every Figma MCP job, reads as well as writes. It adds a short section on reading: read by node, and read each frame once. If you call `/figma-writes` yourself, call `/figma-mcp` now.
- ux-review and handoff-to-matt-pocock-skills now load it before their first Figma call, so your team's `FIGMA_MCP_FINDINGS.md` reaches every skill that touches Figma, not only the ones that write. explore-variants and implement-ux-brief load it before their first Figma call, not their first write.

## 0.5.1

- Briefs follow the usual PRD shape: Problem, Goals and Success Metrics, Users, User Stories, Requirements, Design Scope, Out of Scope, Open Questions.
- User stories and requirements are now apart. A story is a piece of the design a persona can use, with acceptance criteria under it where "done" isn't obvious. Rules that cut across stories, like naming, ordering, shortcuts and what's removed, go under **Requirements** as plain statements: functional (R1, R2…) and non-functional (N1, N2…), which replaces Constraints. Success Criteria becomes Goals and Success Metrics, near the top.
- to-ux-tickets puts stories with their acceptance criteria and functional requirements on each ticket's checklist and leaves none uncovered; ux-review's Brief check, handoff-to-matt-pocock-skills and explore-variants read them all.

## 0.5.0

- New optional skill, `/handoff-to-matt-pocock-skills`, for teams that build with Matt Pocock's engineering skills. Run it in the code repo once a brief's tickets are approved: it reads the brief and the Figma frames its tickets link (states, components and their Code Connect mappings, tokens, interactions, copy, annotations), lays out a handoff for you to check, then tells you to run his `/to-spec` in the same session, followed by `/to-tickets` and `/implement`. Afterwards it links the spec on the brief. It needs the `mattpocock-skills` plugin, and nothing else in this plugin depends on it, so you can ignore it if you don't use his skills.
- ask-codingforux routes to it as an optional step after implement-ux-brief.

## 0.4.2

- figma-writes and implement-ux-brief no longer try to save a named version before writing. The Figma MCP doesn't appear to allow saving versions yet, so the step would end in asking you every time. Figma's automatic version history is the rollback for now; we'll recheck the Figma MCP in a few weeks.

## 0.4.1

- figma-writes now saves a named version to the Figma file's version history (for example "Before <brief>") before the first write to any file that already has content, so you can restore the whole file in one click. If the agent can't save it, it asks you to save one in Figma first. implement-ux-brief saves one version per run, named after the brief, and its UX agents save none of their own, so a run leaves one backup rather than one per ticket.
- The sync folder is gone: restore points were its only use. You can delete the `Sync folder` line from your config.

## 0.4.0

So the skills sit cleanly beside engineering plugins like Matt Pocock's, where "design" can mean system design, names now say **UX**:

- Skills: `to-design-brief` → `to-ux-brief`, `implement-design-brief` → `implement-ux-brief`, `design-review` → `ux-review`, `to-tickets` → `to-ux-tickets`, `to-questionnaire` → `to-ux-questionnaire`, `setup-design-skills` → `setup-codingforux-skills`, `ask-ryan` → `ask-codingforux`.
- Labels: `design-brief` → `ux-brief`, `ready-for-design-agent` → `ready-for-ux-agent`, `ready-for-human` → `ready-for-designer`. The subagents that design tickets are now UX agents.
- The config folder moves from `docs/design/` to `docs/ux/`.
- The block setup writes into `CLAUDE.md` / `AGENTS.md` is now `## UX skills`, wrapped in `<!-- codingforux:start -->` / `<!-- codingforux:end -->` markers. Setup finds and updates its own block by those markers and leaves other plugins' blocks alone, so it no longer overwrites another plugin's `## Agent skills` block.

To migrate, run `/setup-codingforux-skills`: it offers to move `docs/design/` to `docs/ux/` and replace the old block. Rename the labels in your tracker to match.

## 0.3.0

- Two label defaults are renamed so they don't clash with Matt Pocock's skills in the same repo: `ready-for-agent` is now `ready-for-design-agent`, and `ready-for-review` is now `ready-for-designer-review`. To switch an existing setup, rename the labels in your tracker and in `docs/design/labels.md`, or re-run `/setup-design-skills`.
- The subagents that design tickets are now called design agents throughout. "Designer" means a person.

## 0.2.0

- The `## Agent skills` block that setup-design-skills writes now says when to read each file (the config before any design skill or Figma job, the tracker before touching a brief or ticket, the labels before applying one), so agents load the config more reliably. Re-run `/setup-design-skills` to update an existing block.
- setup-design-skills no longer sets up a master design system shared by several products. Every product gets its own complete design folder; if you share standards across products, organise that yourself.
- implement-design-brief now loads figma-writes before its first Figma write, and tells every designer subagent to do the same, so restore points, the call budget and the never-publish rule apply on the main build path.
- design-review and figma-writes keep "brief" for the design brief only. Instructions handed to a subagent are now called its "task".

## 0.1.0

First version. Design skills adapted from Matt Pocock's skills: setup-design-skills, grill-prd, to-questionnaire, to-design-brief, to-tickets, implement-design-brief, explore-variants, design-review, figma-writes, agent-retro and ask-ryan. Includes Matt's writing-for-agents unchanged.
