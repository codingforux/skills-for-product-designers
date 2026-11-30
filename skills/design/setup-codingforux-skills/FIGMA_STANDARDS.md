# Figma standards

This project's Figma rules. `implement-ux-brief` checks against them while building, and `ux-review` reports any frame that breaks one as a hard violation. Keep each rule short and checkable.

## File organization

Every design file uses this layout from its first page. Skills that add pages place them here; wrap-up checks the layout and fixes what drifted.

```
Cover
---
---
<Seam A> / <Flow 1>
<Seam A> / <Flow 2>
💡 <Seam A> / Future state
🧩 <Seam A> components
---
<Seam B>
🧩 <Seam B> components
---
---
🧩 Shared components
📐 Patterns
🗄️ Archive / <Seam A>
🗄️ Archive / Retired components
```

- A **divider** is an empty page named `---`. A double divider separates the three blocks (cover, seams, what's shared); a single divider separates seams.
- **Cover**: the product area, the briefs the file delivers (links), who designed it, and its status. A 1920 by 1080 frame, set as the file thumbnail.
- A **seam** is where the work splits into pages: a product area, a platform, or a group of flows. Name it in the glossary's words so it stands alone in search ("Account sign-in", not "Sign-in").
- **One flow per page**, named `<Seam> / <Flow>` (for example `People / New person`), so a seam's pages sort together. A seam small enough for one page keeps just its seam name.
- **`💡 <Seam> / Future state`**: designs that aren't current and aren't scheduled. Add it only when the seam has something to put on it. Each section's label says why it's there and when it might ship, if known.
- **`🧩 <Seam> components`**: the component mains only this seam uses, in sections by category. Add it when the seam gets its first local main.
- **`🧩 Shared components`**: the mains two or more seams use. A main moves here once a second seam uses it; moving a main between pages of the same file keeps every instance linked.
- **`📐 Patterns`**: one section per pattern, holding its reference example built from instances, a line on the problem it solves and when to use it, and links to the screens that use it.
- **`🗄️ Archive / <Seam>`**: what is no longer current or was explored and dropped, in sections named after what each explored, with one line on why it lost. **`🗄️ Archive / Retired components`**: mains no longer in use.
- Component mains live only on 🧩 pages, so moving a flow between pages never moves a main.
- Specs, builds and reviews ignore 💡 and 🗄️ pages.
- **Working pages** sit inside their seam's divider section while work is open: one page per ticket while a brief is being designed (folded into its flow pages once the brief's last pass is approved), and `<Seam> / <Flow> variants` while variants are compared.
- Leave out pages that would be empty.

## Library and tokens

- Build from library components. Detach only with a note on the frame saying why.
- Bind every colour, type style, spacing and radius to a library variable or style. No raw values.
- Bind to the token named for the role, not one that merely has the right value. A drag source isn't disabled, so it doesn't use `opacity/disabled`.

## Naming

- Frames are named `<Flow> / <Screen> / <State>`, using the glossary's words.
- Layers that a developer will look for are named for what they are, not `Frame 12`.

## Layout

- Use auto layout for stacks and lists, and Figma's grid layout or layout grids where content sits in rows and columns. Pick whichever matches how the layout should respond.
- Design at these breakpoints unless the brief's non-functional requirements change them (for example "mobile is out of scope"):
  - <name>: <width>px

## Copy

- Real copy in the glossary's words, never lorem ipsum.

## Accessibility

- Text meets WCAG AA contrast against its background.
- Touch targets are at least 44 by 44.
