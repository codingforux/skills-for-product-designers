# File structure

The target shape for a wrapped-up project file. The test: anyone can find a shipped screen, one of its states, or why a decision was made, without asking.

## Pages

The page layout is the File organization section of the product's `FIGMA_STANDARDS.md`: the cover, seams of `<Seam> / <Flow>` pages with their 💡 and 🧩 pages, then shared components, patterns and the archive. The file should already follow it, since every skill that adds pages builds in it. Wrap-up checks it and fixes what drifted. For a file that predates it, wrap-up builds it. When the product's `FIGMA_STANDARDS.md` has no File organization section yet, offer to add the one from the `FIGMA_STANDARDS.md` starter in setup-codingforux-skills before planning.

What wrap-up adds on top:

- **Cover**: set its status to "Shipped" and add when it shipped.
- **Explored and dropped** work goes to `🗄️ Archive / <Seam>`, with one line on why it lost. **Deferred** work, which the team still means to build, goes to `💡 <Seam> / Future state`, labelled with why it waits and when it might ship.
- **Working pages** left over (ticket pages, variants pages) are folded into their flow pages, or their contents archived.
- A component the harvest retires moves to `🗄️ Archive / Retired components`.
- A component that belongs in a shared component file the team keeps elsewhere (a component file per product area, say) goes there instead of `🧩 Shared components`. It reaches the shipped frames only once that file is published, and its owner publishes: list it in the report, and swap the frames once it's out.

## Frames and sections

- On each flow page, one **section** per screen holding every state of it side by side, left to right: default, empty, loading, error, edge cases, in the order a user meets the screens.
- The shipped version of a screen lives on its flow page. Older versions move to the Archive; never keep a second copy beside the shipped one.
- Mark each shipped screen's section **Completed** in Dev Mode. Some plans can't set it: report that and move on.
- Annotations and notes that explain a shipped decision stay beside their frame. Ones about work in progress go to the Archive with what they discuss.
