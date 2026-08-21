# HPE Software Delivery Repository

Configures the HPE Software Delivery Repository (SDR) on supported Debian and
Ubuntu systems, refreshes the HPE signing keys on every role execution, and
optionally installs packages from the repository.

The default repository is HPE's Management Component Pack (`mcp`). The role uses
a dedicated `signed-by` keyring instead of the deprecated global APT trusted
keyring. All three HPE RSA public keys are downloaded on every run, imported
individually into a temporary isolated GnuPG home, and exported as one binary
APT keyring. The installed keyring is replaced only when the exported key
material differs, preserving idempotence while still handling HPE certificate
renewals and rotations.

## Requirements

- Ansible Core 2.14 or newer.
- Supported Debian or Ubuntu target with HTTPS access to `downloads.linux.hpe.com`.
- Privilege escalation for package and repository configuration.

## Supported releases

- Debian: bullseye, bookworm, trixie
- Ubuntu: focal, jammy, noble

Galaxy metadata intentionally declares `all` for Debian and Ubuntu because
`ansible-lint` metadata schemas can lag newly released distribution codenames.
Runtime validation in the role enforces the supported release list above.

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
only when the host must intentionally target another HPE suite:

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
| `anro_hpe_sdr_keyring_path` | `/usr/share/keyrings/hpePublicKey.gpg` | Binary HPE keyring path |
| `anro_hpe_sdr_repository_filename` | `hpe-sdr` | APT source filename |
| `anro_hpe_sdr_packages` | `[]` | HPE packages to install |
| `anro_hpe_sdr_package_state` | `present` | `present` or `latest` |

Common MCP packages include `ssacli`, `ssaducli`, `storcli`, `amsd`, and `ssa`.
Package availability varies by distribution and architecture.

## Key handling

The role retrieves these HPE public keys on every run:

- `hpPublicKey2048_key1.pub`
- `hpePublicKey2048_key1.pub`
- `hpePublicKey2048_key2.pub`

Molecule verifies that the resulting keyring includes key IDs `B1275EA3`,
`26C2B797`, and `74C3A4A2`.

## Testing

```bash
ansible-lint
ansible-playbook --syntax-check example/playbook.yml
molecule test
```
