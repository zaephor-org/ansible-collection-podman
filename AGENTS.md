# AGENTS.md

Working notes for anyone (human or agent) changing this repository.

## Repository layout

| Path | Purpose |
| --- | --- |
| `galaxy.yml` | Collection identity and metadata; `build_ignore` lists what stays out of the built artifact. |
| `meta/runtime.yml` | `requires_ansible`, the minimum ansible-core for consumers. |
| `plugins/` | One directory per plugin type: `action/`, `become/`, `callback/`, `connection/`, `doc_fragments/`, `filter/`, `inventory/`, `lookup/`, `module_utils/`, `modules/`, `strategy/`, `test/`, `vars/`. |
| `roles/`, `playbooks/` | Roles and playbooks shipped with the collection. |
| `docs/` | Documentation kept out of the built artifact. |
| `changelogs/` | `config.yaml` (antsibull-changelog) and `fragments/`, one fragment per user-visible change. |
| `README.md`, `LICENSE`, `SECURITY.md` | Purpose and install instructions, MIT license text, private security reporting. |
| `.gitignore`, `.editorconfig` | Files that stay out of git; editor defaults. |

## Payload rules

- The built artifact (`ansible-galaxy collection build`) must never ship `.github/`, `tests/`, `docs/`, or local build output; `galaxy.yml` `build_ignore` keeps them out.
- Every payload type has its directory from the start; a directory with no content yet holds a `.gitkeep` and nothing else.
- No placeholder modules, roles, plugins, or playbooks: add content only when it is real.
- No real endpoints, hostnames, credentials, IPs, or infrastructure identifiers anywhere in the repository.
- `changelogs/fragments/` carries one fragment per change; the first is `initial.yml` (a `minor_changes` entry), and `antsibull-changelog lint` must pass on every fragment.

## Skeleton rule

The four `ansible-collection-*` repositories in `zaephor-org` (`teleport`,
`proxmox`, `podman`, `drivers`) share one identical skeleton, differing only
in `galaxy.yml` identity and topic-specific content. When a convention is
unclear, mirror
[`ansible-collection-proxmox`](https://github.com/zaephor-org/ansible-collection-proxmox),
the reference this skeleton was scaffolded from, then
[`ansible-collection-teleport`](https://github.com/zaephor-org/ansible-collection-teleport).
Do not invent a second layout here. A change to a shared skeleton file (the
layout, the shape of `galaxy.yml`, `AGENTS.md`, `SECURITY.md`, `.editorconfig`,
`.gitignore`) is mirrored to every sibling collection.
