# zaephor.podman

An Ansible collection for managing Podman on hosts.

The repository currently holds the collection skeleton only: the standard
collection layout that modules, roles, plugins and playbooks will land in.
No plugins or roles are distributed yet, and nothing below should be read
as a claim that any exist.

## Requirements

- ansible-core `>=2.21.0` on the controller.

## Installation

The collection is installed from git:

```sh
ansible-galaxy collection install git+https://github.com/zaephor-org/ansible-collection-podman.git,v0.1.0
```

The `v0.1.0` tag is created by the first release (issue #2); until then,
install from a branch or commit ref with the same `,<ref>` syntax.

## Usage

Nothing is distributed yet, so there is nothing to invoke. This section will
document the content once it lands. Playbooks will target the hosts that run
Podman:

```yaml
---
- name: Manage Podman
  hosts: all
  tasks: []
```

See [AGENTS.md](AGENTS.md) for the repository layout and the payload and
skeleton rules.

## License

[MIT](LICENSE)
