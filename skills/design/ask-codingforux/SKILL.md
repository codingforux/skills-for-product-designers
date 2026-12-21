---
name: ask-codingforux
description: Ask which UX skill or flow fits your situation. A router over the skills in this set.
disable-model-invocation: true
---

# Ask codingforux

If the project uses Paperbase, read [Paperbase sources](../paperbase.md) relative to this skill’s real directory first. Configured pages and work orders replace the corresponding file and tracker defaults below.


You don't remember every skill, so ask.

A **flow** is a path through the skills. Most paths run along one **main flow**: a PM's PRD in, a handed-off design out. The **discovery flow** starts from your own question instead, and can join the main flow at the brief. Everything else is standalone, or a discipline that runs underneath.

## The main flow: PRD → reviewed designs

The route most work travels. A PM hands you a PRD and you design it.

1. **`/grill-prd`** sharpens your understanding of the PRD by interview. Paste it, or pass a file, a doc link or a tracker issue. It reads only the personas the PRD affects, marks each PRD item **yours**, **not yours** or **needs alignment**, and parks every question only your team can answer as a `needs-alignment` sub-issue of the brief.
2. **Branch: is anything parked?**
   - **Yes** → **`/to-ux-questionnaire`** gathers the open `needs-alignment` questions into one message. **You** send it; the agent never messages anyone. When the answers come back, bring them to `/to-ux-questionnaire` and it closes each question with its answer recorded.
   - **No** → go straight to step 3.

   If the PM replies with a **new PRD draft** rather than answers, re-run **`/grill-prd`** on it: it compares against the saved snapshot and asks only about what changed.
3. **`/to-ux-brief`** writes the whole brief from the conversation and publishes it as the `ux-brief` issue: problem, goals and success metrics, users, user stories with your personas as actors and their acceptance criteria, requirements (the rules the design must follow, like naming or ordering, and its limits, like platform), scope, out of scope, open questions. Scope changed later? Discuss it (usually by re-running `/grill-prd`), then run `/to-ux-brief` with the brief's link: it shows you a short diff of what changed to approve.
4. **Branch: is this bigger than one slice?**
   - **Yes** → **`/to-ux-tickets`** splits the brief into thin vertical slices, each designed completely and reviewable on its own, and groups them into **passes** with your review after each: it recommends where the reviews go ("review after 2 and 8") and you approve. The tickets are published as sub-issues of the brief, blockers first; pass 1's are labelled `ready-for-ux-agent` (or `ready-for-designer`, for the few only you can design) and later passes wait unlabelled. Then run **`/implement-ux-brief`** on the brief, **starting fresh**: it designs pass 1, which starts with the happy path, moves each finished ticket to `ready-for-designer-review` and stops for your review. Want options? Run **`/explore-variants`** to see alternatives beside it in Figma. Close the tickets you approve, then say go or run it again: it opens the next pass, with one UX agent per ticket, in parallel where blockers allow, and stops again at its end.
   - **No** → **`/implement-ux-brief`** on the brief itself.

   Either way, **`/implement-ux-brief`** builds frames from your library, following `FIGMA_STANDARDS.md` from the start, and checks each pass for hard violations before handing it back. Run **`/ux-review`** yourself for a separate review. What's left for you is the judgement calls and the frames to review, like a pull request. Agents work on one page per ticket; after your go on the last pass, it moves the frames onto the flow pages the File organization layout calls for.
5. **Optional: handing off to code.** If your team builds with Matt Pocock's engineering skills, run **`/handoff-to-matt-pocock-skills`** in the code repo once every ticket is approved. It reads the brief and the frames and lays out the handoff, then you run his **`/to-spec`** in the same session, followed by his `/to-tickets` and `/implement`. Not using his skills? Skip this step.
6. **`/wrap-up-figma-file`**, once the project ships. Its Figma file holds everything by then: flows, states, explorations, detached instances. It checks the file's pages against the File organization layout in `FIGMA_STANDARDS.md`, which every skill builds in from the first page, then plans a tidy (fixing what drifted, archiving what didn't ship, moving what was deferred to Future state) and a harvest (which repeated builds become components and how they're built, and which patterns get documented as the way the product solves a problem), walks you through each decision, then applies what you approve. Library proposals and design system entries come back to you to pass on.
7. **`/agent-retro`**, after a session that went wrong or cost a lot of Figma calls. It suggests fixes to your standards, design system docs or glossary, most serious first, and writes only the ones you approve.

### Context hygiene

Keep steps 1–4 in **one unbroken context window** where you can, so the grilling, brief and tickets all build on the same thinking. The same goes for `/handoff-to-matt-pocock-skills` and `/to-spec`: run them back to back, since `/to-spec` writes from the conversation. Your team's reply often takes days, and that's fine: the PRD snapshot, the brief and its `needs-alignment` sub-issues carry what was settled, so a new session picks up from them. `/implement-ux-brief` starts fresh, working from the brief and its tickets.

If a session runs long before `/to-ux-tickets`, don't push on degraded; compact at the nearest phase boundary and carry on (see Phase boundaries).

## The discovery flow: your own question → a readout

When nobody handed you a PRD: a hunch to check, coworkers or customers to interview, competitors or Mobbin to scan.

1. **`/discovery`** with the idea **charts** it. It names the **destination** with you (a brief you own, a pitch, doc updates or a decision), then creates a **map** on the tracker labelled `ux-discovery`, whose child tickets are questions. Research and pattern scans run at once in subagents.
2. **`/discovery`** with the map **works** the next ticket, one per session. An interview takes two sessions: a discussion guide, then the synthesis once you bring your notes. Questions someone else can answer in writing are parked as `needs-alignment` children of the map, for **`/to-ux-questionnaire`**.
3. **`/discovery`** with a map that has no open tickets **wraps up**: a readout written for the people who will act on it, saved to the research folder. When the destination is a brief, run **`/to-ux-brief`** in the same session, and the main flow carries on at step 4.

## Underneath

One model-invoked reference runs *beneath* the other skills whenever the agent reads or writes Figma. Reach for it directly when a **Figma MCP call** is the problem, or let the skills above pull it in. Token rules come from your design system docs and `FIGMA_STANDARDS.md`, not a skill.

- **`/figma-mcp`**: the playbook for reading and changing Figma files safely through the Figma MCP: account, call budget, scope, never publishing the library. How to call each tool stays with Figma's own skills.

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the brief, one ticket's design. At the **boundary** between two of them you have four options:

- **Continue**: stay put. Costs nothing, loses nothing.
- **Clear**: start a new session, when nothing here matters to what's next.
- **Subagent**: send a tightly-scoped task to its own window and get a report back.
- **Compact**: compress this context and carry on with the summary. The **default**, at the bottom of the tree rather than the first reach.

Read [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) for the ordered tree and the reasoning behind each branch. Make the decision **at** a boundary; mid-phase, continue or split the rest into subagents.

## Standalone

Off the main flow.

- **`/ux-review`**: review any Figma page or frames against a brief or ticket, on three axes in parallel (System, Brief, Completeness). Each finding is a hard violation or a judgement call. Reports in chat; it posts Figma comments only when you ask. Reach for it on its own whenever you want a second look at a design, yours or anyone's.
- **`/to-ux-questionnaire`** also works outside the main flow: whenever what's blocking you is in **someone else's** head, it writes them the questions to answer.

## Precondition

**`/setup-codingforux-skills`**: run once per product before your first flow. It checks the Figma MCP can write (and stops if it can't), then sets up the UX folder, issue tracker, labels, Figma files, standards, glossary and personas the other skills assume.
