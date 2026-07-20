# Personal Knowledge System

A private, versioned, searchable institutional memory. Built on Obsidian (editing + linking), Git (history), GitHub (private backup), and OneDrive (device sync).

## Structure

| Folder | Purpose |
|--------|---------|
| `01 Inbox` | Quick capture; processed regularly |
| `02 Daily Notes` | One note per day (`YYYY-MM-DD.md`) |
| `03 Companies` | One page per company (never a folder) |
| `04 People` | One page per person |
| `05 Meetings` | `YYYY-MM-DD Meeting - Topic.md` |
| `06 Projects` | Active projects |
| `07 Legal` | One page per legal matter |
| `08 Investments` | Investment analyses and decisions |
| `09 Properties` | Property records |
| `10 Frameworks` | Reusable thinking tools |
| `11 Reading` | Books, articles, notes on them |
| `12 Templates` | Note templates (used by Obsidian) |
| `13 Published` | Reports and deliverables + their source trail |
| `14 Archive` | Anything no longer active |
| `Sources` | Raw evidence: PDFs, emails, transcripts, audio, images |
| `Assets` / `Attachments` | Images and files embedded in notes |

## Conventions

- **Pages, not folders**: a company is `03 Companies/Twiga Foods.md`, not a folder tree.
- **Frontmatter on everything**: every note declares `type`, `status`, and links — this is what makes the system queryable.
- **Evidence trail**: files dropped into `Sources/` get a citation stub note (template: `Source.md`) recording origin and what cites it.
- **ISO dates**: `2026-07-20` prefixes keep everything chronological.
- **Daily commit**: `git add . && git commit -m "what changed"` each evening.

## Start Here

Open `Home.md`.
