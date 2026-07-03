# The Perpetual Library

An anonymous, perpetual, horizontally scrolling library. Anyone can create a
journal, which is shelved at a random coordinate (`section-shelf-slot`, e.g.
`3-2-11`). Drafts can be edited by their creator; publishing is forever — a
published journal can never be changed. No accounts, no names.

## Run it

```
npm install
npm start        # serves http://localhost:3000
```

## How it works

- **`server.js`** — Express server: static frontend + JSON API.
- **`store.js`** — datastore (JSON file at `data/library.json`). Owns the
  library layout (4 shelves × 16 slots per section), coordinate generation,
  and the publish/immutability rules. Swap this module for a real database
  when deploying.
- **`public/`** — the frontend. Renders every section as a bookcase, books as
  colored spines at their coordinates, plus the reader, editor, and
  coordinate-lookup UI.

### Anonymity & ownership

Creating a journal returns a one-time `editToken`, kept in the creator's
browser (`localStorage`, under "My journals"). Only requests carrying that
token can edit or publish the draft. Anyone can read anything by clicking a
book or typing its coordinate.

### Growth

The library starts 6 sections wide and gains a section for every ~24 books,
so it fills sparsely and expands forever.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/library` | layout + all book metadata (no contents/tokens) |
| POST | `/api/journals` | create draft at a random coordinate (returns `editToken` once) |
| GET | `/api/journals/:id` | read a journal, including content |
| GET | `/api/coordinate/:coord` | look up a journal by coordinate |
| PUT | `/api/journals/:id` | edit a draft (needs `token`) |
| POST | `/api/journals/:id/publish` | publish forever (needs `token`) |

## Planned

- LLM librarian for finding topics/books to read
- Journal cover & spine customization
