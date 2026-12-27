# Homelab Documentation

This repository documents the design, installation, and ongoing configuration of my home lab. It started as a repurposed desktop PC and now serves as the platform for virtualization, Linux experiments, Kubernetes practice, monitoring, and self-hosted application deployments.

## Hardware at a Glance

| Component | Specification |
| --- | --- |
| Form factor | Desktop PC |
| CPU | Intel Core i7 (9th generation) |
| RAM | 32 GB |
| SSD | 128 GB (Proxmox VE host + VM boot disks) |
| HDD | 512 GB (ISO images, backups, bulk data) |

See [Hardware Overview](docs/hardware/overview.md) for the full breakdown and storage layout.

## Documentation Index

### 1. Host & Virtualization
- [Hardware Overview](docs/hardware/overview.md) — parts list, BIOS preparation, and how the two drives are used
- [Installing Proxmox VE](docs/proxmox/installation.md) — from writing the ISO to a USB stick through first login to the web UI
- [Proxmox Storage & ISO Uploads](docs/proxmox/storage-and-isos.md) — post-install setup, adding the 512 GB HDD, and uploading the Debian 13 ISO

### 2. Guests & Platforms
- [Debian 13 VM Setup](docs/debian/vm-setup.md) — creating the VM in Proxmox, installing Debian 13, and guest post-install
- [First Deployment (K3s)](docs/deployment/first-deployment.md) — initial Kubernetes deployment notes on Debian

### 3. Projects & Monitoring
- [IronQuest — Project & Deployment Plan](docs/projects/ironquest.md) — what the Strength Goals App is and how it will be deployed to the homelab server
- [Server Performance Metrics Script](docs/monitoring/server-stats.md) — usage notes for the bash metrics script
- [`scripts/monitoring/server-stats.sh`](scripts/monitoring/server-stats.sh) — the script itself

## Roadmap

- [x] Assemble desktop host and install Proxmox VE
- [x] Add secondary HDD storage and upload Debian 13 ISO
- [x] Create Debian 13 VM and complete OS installation
- [x] Deploy K3s and verify `kubectl` access
- [ ] Deploy IronQuest into the Debian 13 VM
- [ ] Centralize backups and monitoring

## Conventions

Commands shown with `#` or `$` are run as root or a regular user respectively. Replace example IP addresses, hostnames, and passwords with values that match your own network.
