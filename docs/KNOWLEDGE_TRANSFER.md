# Knowledge Transfer: book-list-schema

_Last updated: 2026-12-04 12:40 ET by CTO Assistant 1_

_Public repo: this document intentionally lists no private identifiers, box paths or secret inventory._

## Purpose and architecture
Public repo holding one file, `itemlistschema`: a JSON-LD `ItemList` snippet describing a recommended marketing-book list (book names, descriptions, cover image URLs under jenkinsjames.com/wp-content/uploads). Last commit Sep 18 2020. It is meant to be pasted into a WordPress page; where it is pasted today: unknown.

## Where it runs
| Component | Host | Schedule | Function / job id |
|---|---|---|---|
| (none) | Nothing runs from this repo | none | none |

## Data stores
| Store | Table / path | What it holds | Backup location |
|---|---|---|---|
| GitHub | this repo | the files themselves | this repo (GitHub is the backup) |

## Secrets (names and paths only, never values)
None. This repo holds no secrets and needs none. Never commit any.

## How to run and test
No code or tests. Validate with Google's Rich Results Test or the schema.org validator.

## Rollback
Docs-only changes: `git revert` the commit. Content files are plain text, so any older version is recoverable from git history.

## Current status and known gotchas
Static, dormant since 2020. Public repo: keep it free of private data.

## Owners and users
Owner: James. No bot consumes it. Maintained by: unknown.

## AI bridge (handoff for Claude, ChatGPT, or another AI)
Read `itemlistschema` (one file). Nothing to deploy. Do not publish it to a live site without James's OK.
