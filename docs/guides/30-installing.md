# Installing the roles

> **Note:** This document was generated automatically. It may contain errors, discrepancies or be hard to read, and requires review by the human author.

The roles are one Ansible [collection](../glossary.md), installed from git. The tag in `version` is a [release](../glossary.md) of this repository.

## Install

Add the collection to the project's `requirements.yml`.

```yaml
collections:
  - name: https://github.com/storm-legacy/ansible-ubuntu-roles.git
    type: git
    version: v0.1.0
```

Point Ansible at a folder in the project, in `ansible.cfg`:

```ini
[defaults]
collections_path = collections
```

Install it, along with the `community.general` collection it depends on:

```sh
ansible-galaxy collection install -r requirements.yml -p collections
```

To pin that one as well, list it in `requirements.yml` with an exact version.

## Commit the roles for an air-gapped network

[Vendor](../glossary.md) the collections: commit the `collections/` folder after installing. A clone of the project then runs without Ansible Galaxy or GitHub. Do not list `collections/` in `.gitignore`.

To carry archives instead of a folder, download them on a connected machine:

```sh
ansible-galaxy collection download -r requirements.yml -p collection-archives
```

Then install them on the isolated one:

```sh
cd collection-archives
ansible-galaxy collection install -r requirements.yml -p ../collections --offline
```

## Managed hosts without internet access

The roles still install software on the hosts. Set these variables to internal mirrors. Checksums are verified against the mirror's files too.

| Role | Variables |
|---|---|
| `docker` | `docker_apt_url`, `docker_key_url`, `docker_ufw_docker_url` |
| `warpgate` | `warpgate_url` |
| `zabbix_agent` | `zabbix_agent_apt_url`, `zabbix_agent_key_url` |

`docker` and `zabbix_agent` also install packages from the host's apt sources, so point those at a mirror as well.

## Upgrade by hand

Change `version` and run the install command again. It replaces the whole installed copy, so no old files stay behind. A project that commits `collections/` then commits the result.
