# UX config

How the UX skills find this product's design files and Figma files.

## Product

- **Product**: <name>
- **UX folder**: `docs/ux/`
- **Design system docs**: `<where the team documents its design system: a folder, a registry, a docs site or another repo; or "none">`
- **Research**: `research/` in the UX folder. `/discovery` saves one readout per map here.

## Figma

- **Account**: <the Figma account to use; when the connector asks, answer with this account instead of stopping>
- **Team**: `<plan key from whoami, e.g. team::123>`
- **Libraries**: published by <owner> only; the agent never publishes them.
  - <name>: `<file key>` (<link>)
- **Design files go in**: one of
  - a project folder: `<project id>` (<link>). Each brief gets a new file here, named after the brief.
  - a product file: `<file key>` (<link>). Each brief's pages go in it, placed by the File organization section of `FIGMA_STANDARDS.md`.

## In this folder

- **`FIGMA_STANDARDS.md`**: the project's Figma rules. Read it before building or reviewing frames.
- **`glossary.md`**: the product's own words. Use them in every brief, ticket, frame name and piece of copy.
- **`personas/`**: one file per persona, plus `index.md` with one line each. Open these only when your skill says to, and only the personas the work affects.
- **`briefs/`**: briefs, PRD snapshots, questions and tickets, when the issue tracker is local markdown.
- **`research/`**: readouts from `/discovery`, one file per map.

If any of these files don't exist, **proceed silently**. Don't flag their absence.
