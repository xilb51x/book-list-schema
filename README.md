# book-list-schema

README v1.0 — updated Dec 16 2026

**What it is:** a JSON-LD (schema.org `ItemList`) snippet for a recommended marketing-books list (four books, each with name, description, cover image URL and page URL), written to be pasted into a WordPress blog post so search engines can read the list.

**Status:** Legacy (2020), not maintained. Last content commit Sep 18 2020. Nothing runs from this repo; where it is pasted today is unknown.

## Files
| File | What it holds |
|---|---|
| `itemlistschema` | The `<script type="application/ld+json">` ItemList snippet |
| `CHANGELOG.md` | Change history |
| `docs/KNOWLEDGE_TRANSFER.md` | Full handoff doc |
| `CLAUDE.md` | Rules for AI coding partners |

## How to use
1. Copy the whole `itemlistschema` file.
2. Paste it into the target page's HTML (WordPress custom-HTML block or header-script area).
3. Validate with Google's Rich Results Test or the schema.org validator.

No code, no tests, no secrets. Public repo: keep it free of private data. Do not publish to a live site without James's OK.

See the [knowledge-transfer doc](docs/KNOWLEDGE_TRANSFER.md) for the full handoff.
