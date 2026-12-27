# Installing Proxmox VE

This documents the standard installation of Proxmox VE on the desktop host, starting from a bootable USB stick and ending at the first login to the web management interface.

## Prerequisites

- The desktop PC from [Hardware Overview](../hardware/overview.md), with VT-x enabled in BIOS
- A USB flash drive (8 GB or larger; all data on it will be erased)
- Another machine to download the ISO and write the USB stick
- An Ethernet cable connected to the home router/switch
- The [Proxmox VE ISO](https://www.proxmox.com/en/downloads) (latest stable release)

## Step 1 — Download and Verify the ISO

1. Download the Proxmox VE ISO image from the official Proxmox downloads page.
2. On the download page, copy the published SHA256 checksum and verify the file locally:

```bash
# Linux
sha256sum proxmox-ve_*.iso

# Windows (PowerShell)
Get-FileHash .\proxmox-ve_*.iso -Algorithm SHA256
```

Compare the output with the checksum on the Proxmox website before continuing.

## Step 2 — Create a Bootable USB Stick

**On Linux** (replace `sdX` with the USB device — double-check with `lsblk` or `dmesg`, this erases the whole device):

```bash
sudo dd if=proxmox-ve_*.iso of=/dev/sdX bs=1M status=progress conv=fsync
sudo sync
```

**On Windows** with [Rufus](https://rufus.ie/):

1. Insert the USB stick and launch Rufus.
2. **Device**: select the USB stick.
3. **Boot selection**: choose the downloaded Proxmox VE ISO.
4. **Partition scheme**: `GPT` for UEFI (or `MBR` for legacy BIOS, matching the firmware mode).
5. **File system**: `FAT32`.
6. Click **Start**, confirm the erase warning, and wait for completion.

## Step 3 — Boot from the USB Stick

1. Insert the USB stick into the desktop PC and power it on.
2. Open the motherboard boot menu (commonly `F12`, `F11`, `F8`, or `Esc`) and choose the **UEFI: <USB device>** entry.
3. The Proxmox boot menu appears. Select **Install Proxmox VE** and press `Enter`.
   - If hardware is not detected correctly, choose **Install Proxmox VE (Debug mode)** for a shell with diagnostics.
4. The installer loads the Debian-based environment and opens the graphical installer.

## Step 4 — Walk Through the Installer

1. **Welcome / EULA**: read and accept the license agreement.
2. **Select Target Disk**:
   - Choose the **128 GB SSD** as the installation disk. Do **not** select the 512 GB HDD.
   - Expand **Options** to choose the filesystem:
     - Default standard setup: **ext4** with **LVM-thin** (`local-lvm`) for VM disks — recommended for this host.
     - ZFS is available if you prefer software RAID/compression, but ext4 is simpler on a single SSD.
   - Click **Next**.
3. **Country, Time Zone and Keyboard Layout**: select your country, time zone, and keyboard layout, then click **Next**.
4. **Administration Password and Email**:
   - Set a strong `root` password (required for the web UI and SSH).
   - Enter an email address for system notifications (can be a local/admin address).
   - Click **Next**.
5. **Network Configuration**:
   - **Hostname**: e.g. `pve` (or `pve.homelab.local`).
   - **IP Address**: choose a static address on your LAN, e.g. `192.168.1.10`, or leave DHCP if your router reserves leases.
   - **Gateway**: your router, e.g. `192.168.1.1`.
   - **DNS Server**: your router or a public resolver, e.g. `1.1.1.1` / `8.8.8.8`.
   - Confirm that the management interface is the wired NIC, then click **Next**.
6. **Summary**: review the disk, hostname, and network settings and click **Install**.

## Step 5 — Reboot and First Login

1. When the installer reports success, click **Reboot** and remove the USB stick so the machine boots from the SSD.
2. From another computer on the same network, open:

```text
https://192.168.1.10:8006
```

3. Log in with username `root` and the password set during installation.
4. Accept the browser's self-signed certificate warning (Proxmox generates its own certificate by default).
5. You should see the Proxmox VE dashboard with the node `pve` online, and `local` / `local-lvm` storage available.

## Step 6 — Initial Host Check and Updates

On the Proxmox host (via SSH or the web UI **Shell**):

```bash
pveversion -v
pvesm status
```

Switch to the community/no-subscription APT repository if you do not have a Proxmox subscription, then update:

```bash
# Comment out "deb https://enterprise.proxmox.com/debian/pve ..." in:
nano /etc/apt/sources.list.d/pve-enterprise.list

# Add the no-subscription repository (use "bookworm" for PVE 8, "trixie" for PVE 9):
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  > /etc/apt/sources.list.d/pve-no-subscription.list

apt update
apt full-upgrade -y
```

Remove the enterprise repo nag popup (optional):

```bash
sed -i 's/^NR\s*:/\/\/ NR:/' /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js
systemctl restart pveproxy
```

## Next Steps

- [Proxmox Storage & ISO Uploads](storage-and-isos.md) — add the 512 GB HDD and upload the Debian 13 ISO
- [Debian 13 VM Setup](../debian/vm-setup.md)
