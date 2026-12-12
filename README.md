category: Storage & Filesystems
script number: MNT-0302.001

# MNT-0302.001: tmpfiles-cleanup

## Project Summary
Manages a systemd-tmpfiles drop-in for age-based staging cleanup and checks disk utilization. Distributed as a named Git submodule (`submodules/MNT-0302.001-tmpfiles-cleanup`) within [`Kdacones94/Debian-Systemd-Example-Services`](https://github.com/Kdacones94/Debian-Systemd-Example-Services.git) for Debian 13 (Trixie).

## Package Dependencies
Required Debian packages for this submodule and runtime service:

| Package | Role & Purpose |
| :--- | :--- |
| `systemd` | Required runtime/tooling package for `MNT-0302.001` |
| `coreutils` | Required runtime/tooling package for `MNT-0302.001` |
| `gawk` | Required runtime/tooling package for `MNT-0302.001` |

## Directory Structure
```text
submodules/MNT-0302.001-tmpfiles-cleanup/
├── bin/
│   └── MNT-0302.001-tmpfiles-cleanup.sh          # Main idempotent administration script
├── systemd/
│   ├── MNT-0302.001-tmpfiles-cleanup.service     # Hardened oneshot systemd service unit
│   └── MNT-0302.001-tmpfiles-cleanup.timer       # Recurring systemd timer unit
├── metadata/
│   ├── manifest.json             # Submodule metadata and dependencies
│   └── MANIFEST.sha256           # SHA-256 checksums of repository files
├── .env.example                  # Default environment variable template
├── .gitignore                    # Git ignore patterns
├── CHANGELOG.md                  # Release changelog
├── LICENSE                       # MIT License
└── README.md                     # Submodule documentation
```

## File Descriptions & Target Locations
| Repository File | Installed Path on Debian | Purpose |
| :--- | :--- | :--- |
| `bin/MNT-0302.001-tmpfiles-cleanup.sh` | `/usr/local/sbin/MNT-0302.001-tmpfiles-cleanup.sh` | Idempotent Bash script (`0750`). |
| `systemd/MNT-0302.001-tmpfiles-cleanup.service` | `/etc/systemd/system/MNT-0302.001-tmpfiles-cleanup.service` | Hardened `oneshot` service (`0644`). |
| `systemd/MNT-0302.001-tmpfiles-cleanup.timer` | `/etc/systemd/system/MNT-0302.001-tmpfiles-cleanup.timer` | Recurring `systemd` timer (`daily`, `0644`). |
| `.env.example` | `/etc/default/MNT-0302.001-tmpfiles-cleanup` | Configuration overrides (`0640`). |

## Setup Instructions
```bash
git submodule add https://github.com/Kdacones94/MNT-0302.001-tmpfiles-cleanup.git submodules/MNT-0302.001-tmpfiles-cleanup
sudo install -m 0750 bin/MNT-0302.001-tmpfiles-cleanup.sh /usr/local/sbin/
sudo install -m 0640 .env.example /etc/default/MNT-0302.001-tmpfiles-cleanup
sudo install -m 0644 systemd/MNT-0302.001-tmpfiles-cleanup.* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now MNT-0302.001-tmpfiles-cleanup.timer
```
