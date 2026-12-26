# Contributing

## Setup

```sh
mise install          # install dependencies
mise run init         # enable git hooks
mise run init-claude  # optional: link Claude Code to the agent files
```

## Commit messages

Commits follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>)!: <subject>

<body>

<footer>
```

- **Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
- **Scope:** optional, usually the role, e.g. `feat(docker): add a registry mirror`
- **Breaking changes:** `!` after the type/scope or a `BREAKING CHANGE:` footer
- **Header:** at most 72 characters, imperative mood, lowercase subject, no trailing period
- **Body:** optional, explains _why_, wrapped at 72 characters

The `commit-msg` hook enforces these rules.

## Checks

`mise run lint` runs every check, and the `pre-commit` hook runs it before each commit:

- `lint:ansible` - roles and collection manifest with ansible-lint
- `lint:editorconfig` - files follow `.editorconfig`
- `lint:links` - links between Markdown files
- `lint:shell` - shell scripts and mise tasks with ShellCheck
- `lint:secrets` - secret scan with Trivy
- `lint:deps` - dependency scan with Trivy, fails on `HIGH` and `CRITICAL` vulnerabilities
- `lint:yaml` - YAML files with yamllint

`mise run lint-staged` runs the link, shell, YAML and EditorConfig checks on staged files only.

Accept a reviewed Trivy finding by adding its ID to `.trivyignore`.

## Releases

Projects install the roles by release tag, so a change reaches them only after a release. Versions come from commit types. Run `mise run release` on `main`, then `git push --follow-tags`. See [docs/guides/20-versioning.md](docs/guides/20-versioning.md).

## Ownership

The author of a commit takes full ownership of its content, regardless of the tools used to produce it. AI attribution is forbidden in commits, pull requests, code and docs:

- no `Co-authored-by` trailers naming an AI model or tool
- no `Assisted-by` or `Generated-by` trailers
- no "Generated with ..." footers or comments

Human co-authors are welcome.
