# Debian 13 VM Setup on Proxmox

This walks through creating a Debian 13 ("trixie") virtual machine on Proxmox VE using the uploaded ISO, completing the standard Debian installation, and preparing the guest for deployments.

## Prerequisites

- Proxmox VE installed and reachable at `https://192.168.1.10:8006` (see [Installing Proxmox VE](../proxmox/installation.md))
- The Debian 13 ISO uploaded to `local` or `hdd-storage` (see [Proxmox Storage & ISO Uploads](../proxmox/storage-and-isos.md))
- 32 GB RAM available on the host (plenty for a 4 GB guest plus other VMs)

## Step 1 — Create the Virtual Machine

In the Proxmox web UI, click **Create VM** (top right) and complete each tab:

### General
- **Node**: `pve`
- **VM ID**: `100` (or next available)
- **Name**: `debian-13`
- Click **Next**.

### OS
- **ISO image**: select `debian-13.0.0-amd64-netinst.iso` from `local` (or `hdd-storage`)
- **Guest OS**: `Linux`
- **Kernel**: `6.x - 2x` (or the closest available kernel option)
- Leave **Use Guest Agent** unchecked for now (we install `qemu-guest-agent` inside Debian after the OS install).
- Click **Next**.

### System
- **Machine**: `q35`
- **BIOS**: `OVMF (UEFI)` and tick **Add EFI Disk** (select `local-lvm` or `local`)
- **SCSI Controller**: `VirtIO SCSI single`
- Tick **Qemu Agent** to expose the agent device to the guest.
- Click **Next**.

### Disks
- **Bus/Device**: `SCSI`
- **Storage**: `local-lvm` (fast 128 GB SSD)
- **Disk size**: `64 GB` (adjust as needed; the 512 GB HDD can be attached later for data)
- Tick **SSD Discard** (`discard=on`) for TRIM support.
- Click **Next**.

### CPU
- **Cores**: `2` (increase to `4` for heavier builds/Kubernetes)
- **Sockets**: `1`
- **Type**: `host` (best performance; exposes host CPU features to the guest)
- Click **Next**.

### Memory
- **Memory**: `4096` MiB (4 GB)
- Leave **Ballooning Device** enabled so Proxmox can reclaim unused RAM.
- Click **Next**.

### Network
- **Bridge**: `vmbr0`
- **VLAN Tag**: leave empty unless you use VLANs
- **Model**: `VirtIO (paravirtualized)` — best performance under Proxmox
- Click **Next**.

### Confirm
- Review the summary and click **Finish**. Do **not** start the VM yet if you want to double-check settings; otherwise click **Start** after creation.

Equivalent CLI command for reference:

```bash
qm create 100 \
  --name debian-13 \
  --memory 4096 --cores 2 --cpu host \
  --net0 virtio,bridge=vmbr0 \
  --bios ovmf --machine q35 \
  --scsihw virtio-scsi-single \
  --agent enabled=1 \
  --ide2 local:iso/debian-13.0.0-amd64-netinst.iso,media=cdrom \
  --scsi0 local-lvm:64,discard=on \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=1 \
  --bootdisk scsi0
```

## Step 2 — Install Debian 13

1. Select the VM `100 (debian-13)` and click **Start**.
2. Click **Console** (noVNC) to open the VM display.
3. Choose **Install** (or **Graphical Install**) from the Debian boot menu.
4. Follow the installer prompts:
   - **Language, Location, Locales, Keyboard**: select your preferences.
   - **Network**: hostname `debian-13`, domain (e.g. `homelab.local`). DHCP should pick up an address from your router; note it for SSH access.
   - **Set up users and passwords**: set a root password, then optionally create a regular user account (recommended for day-to-day SSH use).
   - **Partitioning**: **Guided - use entire disk** → select `/dev/vda` → **All files in one partition** (or separate `/home` if preferred) → **Finish partitioning and write changes to disk** → **Yes** to confirm.
   - **Configure the package manager**: choose a Debian mirror (e.g. `deb.debian.org`), leave HTTP proxy blank unless needed.
   - **Software selection**: deselect **Debian desktop environment** and **GNOME** (headless server); select **SSH server** and **standard system utilities**, then continue.
   - **Install the GRUB boot loader**: **Yes**, install to `/dev/vda`.
5. When installation completes, choose **Reboot**.

## Step 3 — Eject the Installation ISO

Before or during the reboot, remove the installer CD so the VM boots from the 64 GB virtual disk:

- **VM → Hardware → CD/DVD Drive (ide2) → Remove**, or set media to **None**.

If the VM boots back into the Debian installer, the ISO is still attached — remove it and reboot again.

## Step 4 — Guest Post-Install

Log in via the Proxmox console or SSH (`ssh user@<vm-ip>`):

```bash
sudo apt update
sudo apt full-upgrade -y

# Install useful server tools and the Proxmox guest agent
sudo apt install -y qemu-guest-agent sudo curl wget git htop ufw \
  ca-certificates gnupg

sudo systemctl enable --now qemu-guest-agent
```

From the Proxmox host, confirm the guest agent is responding:

```bash
qm agent 100 ping
```

### Give the VM a Static IP (optional but recommended)

Edit `/etc/network/interfaces` (or use NetworkManager if installed) to set a fixed address, for example `192.168.1.50/24`, gateway `192.168.1.1`, DNS `1.1.1.1`:

```text
auto ens18
iface ens18 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 8.8.8.8
```

Apply with `sudo systemctl restart networking` (or reboot) and verify with `ip addr` and `ping 192.168.1.1`.

### Basic Hardening

```bash
# Allow SSH and HTTP/HTTPS only
sudo ufw allow OpenSSH
sudo ufw enable

# Copy an SSH public key from your workstation for key-based login
mkdir -p ~/.ssh && chmod 700 ~/.ssh
# add your public key to ~/.ssh/authorized_keys
```

### Snapshot / Backup

In Proxmox, take a first backup of the clean VM: **VM → Backup → Backup now** targeting `hdd-storage` (the 512 GB HDD). This gives a known-good restore point before installing workloads.

## What Runs on This VM

- [First Deployment (K3s)](../deployment/first-deployment.md) — Kubernetes cluster installation
- [IronQuest — Project & Deployment Plan](../projects/ironquest.md) — planned self-hosted deployment
- [Server Performance Metrics Script](../monitoring/server-stats.md) — local monitoring helper
