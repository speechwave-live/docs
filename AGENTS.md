This is the documentation site for Speechwave, built with Jekyll and the
just-the-docs theme and published at https://docs.speechwave.live.

## Related repositories

Sibling repos live next to this one:

- `../speechwave`: the Phoenix server. Its `GLOSSARY.md` is the source of truth
  for terminology, so use its terms in the docs.
- `../chrome-extension`: the Chrome extension.

Each repo has its own GitHub issue tracker. File docs work in this repo, and
see `docs/agents/issue-tracker.md` for how to file across repos.

## Agent skills

### Issue tracker

GitHub Issues for `speechwave-live/docs`, via the `gh` CLI. Server and extension work go in their own repos' trackers. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), plus `blocked-on-release`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context, but borrowed: the glossary and ADRs live in `../speechwave`. See `docs/agents/domain.md`.
