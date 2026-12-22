# note-cli — Architektur

## Commands
- `note add <text>` — stores the note at `.notes/db/<sha-hash>`
- `note list` — lists all stored notes with their hash
- `note delete <hash>` — deletes the note with that hash

## Storage
- Directory: `.notes/db/`
- Filename: SHA hash of the note content (no title, no extension)
- A note *is* its content (content-addressed storage)

## History
- `main`: initial → structure → add → list
- `feature/delete`: branches off the 3rd commit of main
- `gh-pages`: static landing page
