# HPE Software Delivery Repository

Configures the HPE Software Delivery Repository (SDR) on Debian-family systems,
keeps HPE signing keys current on every role execution, and optionally installs
packages from the repository.

The default repository is HPE's Management Component Pack (`mcp`). The role uses
a dedicated `signed-by` keyring instead of the deprecated global APT trusted
keyring. HPE's three RSA public keys are retrieved on every run. The binary
keyring is rebuilt only when the published key material changes, so the role
remains idempotent while still detecting HPE key rotations.

## Requirements

- Ansible Core 2.14 or newer.
- Debian-family target with direct HTTPS access to `downloads.linux.hpe.com`.
- Privilege escalation for package/repository configuration.

## Use the role

```yaml
---
- name: Configure HPE SDR
  hosts: hpe_servers
  become: true
  roles:
    - role: anro_hpe_sdr
      vars:
        anro_hpe_sdr_packages:
          - ssacli
          - ssaducli
          - storcli
          - amsd
```

The repository suite defaults to `ansible_distribution_release`. Override it
only when the host's reported codename must intentionally target another HPE
suite:

```yaml
anro_hpe_sdr_distribution: bookworm
```

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `anro_hpe_sdr_base_url` | `https://downloads.linux.hpe.com/SDR` | SDR base URL |
| `anro_hpe_sdr_repository` | `mcp` | HPE repository name |
| `anro_hpe_sdr_distribution` | `ansible_distribution_release` | APT suite/codename |
| `anro_hpe_sdr_channel` | `current` | HPE channel |
| `anro_hpe_sdr_component` | `non-free` | APT component |
| `anro_hpe_sdr_packages` | `[]` | HPE packages to install |
| `anro_hpe_sdr_package_state` | `present` | `present` or `latest` |

Common MCP packages include `ssacli`, `ssaducli`, `storcli`, `amsd`, and `ssa`.
Package availability varies by distribution and architecture.

## Testing

The Molecule layout follows the `anro_certs` role pattern and uses Docker-backed
Ubuntu 22.04 and 24.04 instances. Tests verify the dedicated keyring, repository
configuration, current HPE signing key, package installation, and Molecule's
built-in idempotence pass.

```bash
ansible-lint
molecule test
```
