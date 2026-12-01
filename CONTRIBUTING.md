# Contributing

This is the default guide for every Open Gaming Tools repository. A repository with its own `CONTRIBUTING.md` uses that
one, and its README says how to set it up.

## Making a change

Open an issue before anything bigger than a small fix, so we can agree on the approach first. Keep each pull request to
one change, with tests for the behavior it changes, and run the repository's checks before you push:

- Node packages: `pnpm install` and `pnpm check`.
- Python tools: `python3 -m unittest discover -s tests -t .`.

Pull requests are squash-merged, and the title becomes the commit and the changelog line. Write it as
`type(optional scope): summary`, with the summary in lowercase and in the imperative, no final period, and 72 characters
at most: `fix(cli): accept a relative output path`. The types are `feat`, `fix`, `perf`, `refactor`, `test`, `docs`,
`build`, `ci`, `chore` and `revert`; a breaking change adds `!` after the type. Leave the version and `CHANGELOG.md`
alone, since both change when a release is cut.

Code, comments and docs are in English. Comments say why, not what.

## Dependencies and outside code

Prefer no new runtime dependency, and say why when you add one. Code from elsewhere comes in only under a license
compatible with MIT, with its notice kept, and the pull request says where it came from.

Your contribution is licensed under the repository's `LICENSE`. Commits need no sign-off.
