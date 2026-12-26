# Glossary

> **Note:** This document was generated automatically. It may contain errors, discrepancies or be hard to read, and requires review by the human author.

- **Air-gapped network** - a network without internet access, where everything needed must be brought in or mirrored.
- **Breaking change** - a change that makes existing use of the project stop working. Marked with `!` after the commit type or a `BREAKING CHANGE:` footer.
- **CI** - continuous integration: checks that run on a server for every push or pull request, such as a GitHub Actions workflow.
- **Collection** - the package format of Ansible: roles and other content under one name, such as `storm_legacy.ansible_ubuntu_roles`.
- **Dependency scan** - a check of the project's dependencies, read from lockfiles and manifests, against databases of known vulnerabilities. Run by `mise run lint:deps`.
- **Release** - a version of the project: an annotated `vX.Y.Z` tag on `main` and its section in `CHANGELOG.md`. Created by `mise run release`.
- **Secret scan** - a check of the files git would commit for credentials, keys and tokens. Run by `mise run lint:secrets`.
- **Supply chain attack** - an attack that ships malicious code through a dependency, for example a compromised release of a tool or library.
- **Vendor** - to commit a copy of a dependency into the project that uses it.
