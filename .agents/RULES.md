# Rules

Binding rules for AI agents in this repository. They override your defaults.

## AI.01 Writing rules

- Keep rules short. State the rule, not the reasoning, unless the reason is non-obvious.
- One `##` section per topic, coded `AI.NN` in sequence. Never change or reuse a code. Cite rules by code. `AI.06` and `AI.10` are retired.

## AI.02 Consult rules when unsure

- When unsure how to proceed, re-read this file before acting.

## AI.03 Git only with permission

- Never commit, tag, release or push without explicit permission from the human author.

## AI.04 Commits

- Use Conventional Commits, `<type>(<scope>)!: <subject>`, with types `feat fix docs style refactor perf test build ci chore revert`. Mark breaking changes with `!` or a `BREAKING CHANGE:` footer.
- The type sets the next version: `feat` bumps the minor, `fix`, `perf` and `revert` the patch, a breaking change the major from 1.0.0 and the minor before. Pick it by the change's real effect, see `docs/guides/20-versioning.md`.
- Header at most 72 characters, imperative, lowercase subject, no trailing period. Optional body explains why, wrapped at 72.
- Never add AI attribution to commits, PRs, code or docs: no AI `Co-authored-by`, `Assisted-by` or `Generated-by` trailers, no "Generated with" footers.

## AI.05 Code style

- Applies to all code, including scripts and tasks.
- Write simple code a human can follow with little effort: small units, one responsibility each, easy to extend.
- Prefer clear names over comments. Comment only a non-obvious why, never what the code does or what you changed.
- Write scripts and tasks in POSIX `sh`, with code shared by tasks in `.mise/lib/`.
- Never hard-wrap Markdown: one line per paragraph, list item and blockquote. Indent by multiples of two spaces, so never nest a code block under a numbered list item.

## AI.07 Dependencies

- Write simple logic yourself instead of adding a dependency. You may copy code from a dependency under an MIT-compatible license, such as MIT, BSD, ISC or Apache-2.0, keeping its copyright notice. Never copy GPL, LGPL, AGPL, MPL, SSPL, BUSL or unlicensed code.
- Pin every tool, library, image and action to the newest stable release that is at least 14 days old, comes from a project with a release or commit in the last 12 months, has no known vulnerabilities, and is downloaded from the official source with checksum or signature checks where supported. If it fails a check, pin the newest older release that passes. `mise ls-remote <tool>` lists versions without dates; take release dates from the project's releases, such as `https://api.github.com/repos/<owner>/<repo>/releases`.
- Never pin pre-releases, nightly builds, `latest`, branches or version ranges.
- Pin tools in `[tools]` of `mise.toml`, or on the task with `#MISE tools=` when only one opt-in task uses them.

## AI.08 Docs

- Docs live in `docs/`, one folder per kind, such as `guides/`, each with a `README.md` index that links every file with a one-line description. `docs/README.md` links every index and the glossary.
- Write one topic per file, named `NN-<topic>.md`, and add it to its folder index. The tens digit groups a subject (`10-`, `11-`, then `20-`); `00-` to `09-` are overviews. Indexes and the glossary keep their own names.
- Write short sections in plain words, lists over prose, and link to the glossary instead of redefining terms.
- Put this notice right under the title of every file in `docs/`. Never remove it, and do not add it back where the human author removed it.

  ```text
  > **Note:** This document was generated automatically. It may contain errors, discrepancies or be hard to read, and requires review by the human author.
  ```

## AI.09 Glossary

- `docs/glossary.md` holds every key term, sorted alphabetically, one short definition each. Read it before writing docs, use its terms, and add new terms in the same change.

## AI.11 Checks

- Run `mise run lint` before finishing a change and fix what it reports. `mise run lint-staged` checks only staged files.
- Use the project's tasks, listed by `mise tasks`, instead of doing their job by hand. Run them with `mise run`, not directly.
- Add every new check as a `lint:*` task, so `mise run lint` and the `pre-commit` hook run it.
- Never edit generated files by hand: `mise run release` writes `CHANGELOG.md` and the `version` in `galaxy.yml`.
- Add a Trivy finding to `.trivyignore` only after the human author has reviewed it.

## AI.12 Secrets

- Never print, log or copy values from `.env` or other secret files. Refer to variables by name.

## AI.13 Roles

- Hardening roles do not belong here; they live in the `storm_legacy.ansible_hardening` collection.
- Keep roles generic: no addresses, host names or paths of one project. Anything that differs between projects is a variable.
- Prefix every variable with the role name. Give it a default in `defaults/main.yml`, or an assert that names it when it is required.
- Keep `meta/argument_specs.yml` in sync with the defaults; it is the role's documentation. Add new roles to the table in `README.md`.
- Renaming or removing a role or variable, or changing a default so that hosts behave differently, is a breaking change.
- Pin each download by version and SHA-256 and make its URL a variable for mirrors.
- Never run a role against a live host without explicit permission from the human author.
