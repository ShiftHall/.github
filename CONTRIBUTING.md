# Contribute

## Branches

- `feat/<subject>` : new feature
- `fix/<subject>` : bug fix
- `chore/<subject>` : tools, dependencies, configuration
- `docs/<subject>` : only documentation

The `main` branch must always remain deployable.

## Commits

Format : `type(scope): subject`

Accepted types : `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `perf`,
`build`, `ci`.

The scope corresponds to the repository's role (`backend`, `gateway`, `web`, `infra`,
`docs`, …). A commit addresses a single topic.

## Pull requests

- A PR addresses an issue: link it in the description (`Closes #123`) ;
- Target size: fewer than 400 changed lines ;
- the PR template checklist must be filled out ;
- a review is expected before merging

> The current GitHub plan does not allow enforcing review or CI server-side on private repositories.
> These rules therefore come down to team discipline.

## Rules

- No secrets, tokens, keys or `.env` files in the repository ;
- no `Co-authored-by` trailers, automatic `Signed-off-by` trailers, or mentions 
of a generation tool in commit messages ;
- every structural decision results in an ADR (Architecture Decision Record).