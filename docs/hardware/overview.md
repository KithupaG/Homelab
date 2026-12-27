# Hardware Overview

The homelab host is a repurposed desktop PC. It has enough CPU and memory to run Proxmox VE with several Linux VMs and containers, while the two drives are split between fast OS/VM storage and slower bulk storage.

## Specifications

| Component | Details | Role in the Lab |
| --- | --- | --- |
| CPU | Intel Core i7, 9th generation (Coffee Lake Refresh, 8 cores / 8 threads) | Hosts Proxmox VE and virtual machines; supports Intel VT-x / VT-d for virtualization and passthrough |
| RAM | 32 GB DDR4 | Proxmox host plus multiple VMs/containers (e.g. Debian 13, K3s, databases, monitoring) |
| SSD | 128 GB | Proxmox VE installation, boot disks, and active VM volumes |
| HDD | 512 GB | Secondary storage for ISO images, VM backups, and long-term data |

## Storage Layout

```text
128 GB SSD
├── Proxmox VE host (ext4 / LVM-thin, "local" + "local-lvm")
└── VM boot disks (e.g. Debian 13 root disk, local-lvm)

512 GB HDD
├── ISO image library (Debian 13, Proxmox, other installers)
├── VM backups (vzdump / .tar.zst archives)
└── Bulk / shared data
```

Keeping Proxmox and active VM disks on the SSD gives fast boots and responsive I/O. The HDD holds large, less latency-sensitive files such as ISO images and backup archives so the SSD does not fill up.

## BIOS / UEFI Preparation

Before installing Proxmox VE, make these changes in the motherboard firmware (keys vary by manufacturer, typically `Del`, `F2`, or `F10` on boot):

1. Enable **Intel Virtualization Technology (VT-x)** — required for KVM hardware acceleration.
2. Enable **VT-d** (Intel Virtualization Technology for Directed I/O) if you plan to use PCIe passthrough or IOMMU.
3. Use **UEFI** boot mode where supported (Proxmox supports both UEFI and legacy BIOS installs; stay consistent with the boot mode used to create the USB stick).
4. Disable fast boot if it prevents booting from external USB devices.
5. Note the boot-menu key (`F8`, `F11`, `F12`, or `Esc`) for selecting the USB stick once.

## Network Assumptions

The host is connected to the home network over Ethernet. A static IP address is assigned to Proxmox during installation (example: `192.168.1.10/24`, gateway `192.168.1.1`) so the web UI address never changes after a reboot.

## Next Steps

- [Installing Proxmox VE](../proxmox/installation.md)
- [Proxmox Storage & ISO Uploads](../proxmox/storage-and-isos.md)
