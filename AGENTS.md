# AGENTS.md

Instructions for AI agents working in this repository: the Ansible collection `storm_legacy.ansible_ubuntu_roles`.

## Before you start

You MUST read `.agents/RULES.md` before doing any work in this repository. The rules are binding and override your defaults.

Tools that support imports load it from the line below.

@.agents/RULES.md

## Layout

- `roles/` - the roles; inputs are documented in each `meta/argument_specs.yml`
- `galaxy.yml`, `meta/runtime.yml` - collection manifest; files that must not ship go in `build_ignore`
- `.agents/RULES.md` - all binding rules, always apply
- `.agents/skills/` - task-specific skills, load when relevant
- `docs/` - project documentation: `guides/` and the glossary
- `.mise/tasks/` - mise tasks written as scripts, listed by `mise tasks`; `pre-commit` and `commit-msg` are also the git hooks, enabled by `mise run init`
- `cliff.toml` - versioning and changelog rules used by `mise run release`

