# Domain Docs

How the engineering skills should consume domain documentation when working in this repo.

This docs site has no glossary or ADRs of its own. The server repo (`../speechwave`) owns both, and this repo borrows them. The layout is single-context.

## Before exploring, read these

- **`../speechwave/GLOSSARY.md`**: the source of truth for Speechwave terminology.
- **`../speechwave/docs/adr/`**: read ADRs that touch the feature you're documenting.

If any of these files don't exist, **proceed silently**. Don't flag their absence.

Don't create a `GLOSSARY.md` or `docs/adr/` in this repo. When a term or decision needs resolving, it belongs in the server repo: note it for `/domain-modeling` there, or file an issue in `speechwave-live/speechwave` (see `issue-tracker.md`).

## Use the glossary's vocabulary

When your output names a domain concept (in page copy, a heading, an issue title, a commit message), use the term as defined in the glossary. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (raise it in the server repo).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
