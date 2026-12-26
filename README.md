# ansible-roles

> [!WARNING]
> **Work in progress.** These roles support Ubuntu only (24.04 and 26.04, x86_64). Expect breaking changes.

Ansible collection of reusable roles for installing and configuring services on servers. Versions and checksums are pinned, and download URLs can point to internal mirrors for air-gapped networks. Meant to be used together with [ansible-hardening-roles](https://github.com/storm-legacy/ansible-hardening-roles), which secures the hosts themselves.

## Roles

| Role | Does | Required variables |
|---|---|---|
| `docker` | Docker CE, hardened daemon, ufw-docker | |
| `zabbix_agent` | Zabbix agent 2 with debsums items; Zabbix templates in `zabbix-templates/` | `zabbix_agent_server` to enable it |
| `warpgate` | Warpgate bastion with one target per inventory host | `warpgate_admin_password`, `warpgate_client_key` |

List every variable of a role with `ansible-doc -t role storm_legacy.ansible_ubuntu_roles.<role>`.

## Use in a project

```yaml
# requirements.yml
collections:
  - name: https://github.com/storm-legacy/ansible-roles.git
    type: git
    version: v0.1.0
```

```sh
ansible-galaxy collection install -r requirements.yml -p collections
```

```yaml
- name: Deploy Docker hosts
  hosts: docker
  become: true
  roles:
    - storm_legacy.ansible_ubuntu_roles.docker
```

Needs ansible-core 2.17 or newer. See [installing and air-gapped use](https://github.com/storm-legacy/ansible-roles/blob/main/docs/guides/30-installing.md).

## Requirements on the host

Hardening roles, such as the firewall and sshd setup, are not here. They belong to the `storm_legacy.ansible_hardening` collection in [ansible-hardening-roles](https://github.com/storm-legacy/ansible-hardening-roles). The roles here also run without it.

- `docker` needs `ufw` installed and enabled, and so does `zabbix_agent` once `zabbix_agent_server` is set. Run them after anything that resets ufw, or their rules are lost.
- `zabbix_agent` installs Zabbix 7.0; set `zabbix_agent_version: "6.0"` for a 6.0 server. A host that already has the agent keeps its version until you remove the package.
- `zabbix_agent` always leaves the agent stopped, so a machine image never registers itself. It starts on the next boot.
- The debsums and ClamAV items of `zabbix_agent` only have data on hosts that use the `packages` and `clamav` roles of the hardening collection.
- `docker` and `warpgate` use IPv4 only, so they also work on hosts with IPv6 disabled.
- `warpgate` does not change ufw: open its ports yourself.

## Development

```sh
mise install
mise run init
mise run lint
```

See [CONTRIBUTING.md](https://github.com/storm-legacy/ansible-roles/blob/main/CONTRIBUTING.md).

## License

[MIT](LICENSE)
