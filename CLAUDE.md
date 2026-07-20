# Instructions for AI Assistants

This folder is a personal knowledge system for K. — strategy, operating partnerships, investments, legal matters, and property in Kenya and beyond.

## Rules

1. **Read `README.md`** for the structure. Entry point for humans is `Home.md`.
2. **Templates are law.** New notes of a given type MUST start from the matching template in `12 Templates/` (Company, Meeting, Legal Matter, Person, Investment, Property, Operating Partnership, Published Report, Daily Note, Source). Keep the frontmatter fields.
3. **Pages, not folders.** Never create a folder for a company, person, or matter. One `.md` page each, in the numbered section folder.
4. **Naming**: meetings and daily notes are prefixed `YYYY-MM-DD`. No dates in company/person page names.
5. **Evidence**: raw files go in `Sources/<type>/`; create a companion stub note from the `Source.md` template linking file ↔ notes that cite it.
6. **Update indexes**: when creating a note, add a link to it in that section's `* Index.md` and, if significant, to `Home.md`.
7. **Never delete** — move superseded notes to `14 Archive`.
8. **Wikilinks** (`[[Page Name]]`) for all internal references.
9. When answering questions ("which CEOs have I met twice?"), search frontmatter and backlinks across the vault before answering.
10. Commit messages: plain descriptions of what changed ("Added Twiga Q2 analysis").
