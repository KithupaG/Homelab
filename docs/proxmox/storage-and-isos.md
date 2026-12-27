# Proxmox Storage & ISO Uploads

After the base Proxmox VE install on the 128 GB SSD, the 512 GB HDD is added as secondary storage and the Debian 13 ISO is uploaded so it can be attached to a new VM.

## Default Storage After Installation

Run `pvesm status` or check **Datacenter → Storage** in the web UI:

| Storage | Type | Contents | Backing device |
| --- | --- | --- | --- |
| `local` | Directory | ISO images, backups, templates | 128 GB SSD (`/var/lib/vz`) |
| `local-lvm` | LVM-thin | Disk images, containers | 128 GB SSD |

## Step 1 — Add the 512 GB HDD as Directory Storage

1. Identify the HDD device name on the host:

```bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE
```

   You should see the 128 GB SSD (`sda`) with Proxmox partitions and the 512 GB HDD (`sdb`) unpartitioned.

2. Wipe any existing partition table on the HDD and create a single partition (replace `/dev/sdb` with the correct disk — this destroys all data on it):

```bash
parted /dev/sdb --script mklabel gpt
parted /dev/sdb --script mkpart primary ext4 1MiB 100%
parted /dev/sdb --script set 1 lvm on
```

   For a simple directory storage, format it with ext4 instead and mount it manually:

```bash
mkfs.ext4 -F /dev/sdb1
mkdir -p /mnt/hdd
echo "UUID=$(blkid -s UUID -o value /dev/sdb1) /mnt/hdd ext4 defaults 0 2" >> /etc/fstab
mount -a
df -h /mnt/hdd
```

3. In the Proxmox web UI, go to **Datacenter → Storage → Add → Directory**:
   - **ID**: `hdd-storage`
   - **Directory**: `/mnt/hdd`
   - **Content**: tick **ISO image**, **VZDump backup file**, and **Disk image** (or leave Disk image unchecked if all VM disks live on the SSD)
   - Click **Add**.

Alternatively via CLI:

```bash
pvesm add dir hdd-storage --path /mnt/hdd \
  --content iso,backup,images
```

## Step 2 — Download the Debian 13 ISO

On the Proxmox host shell, fetch the official Debian 13 ("trixie") netinst ISO into the ISO directory so it is immediately visible in the UI:

```bash
cd /var/lib/vz/template/iso
wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.0.0-amd64-netinst.iso
```

If you downloaded the ISO on your workstation instead, upload it from the Proxmox web UI:

1. Select the storage that holds ISO images (**`local`** or **`hdd-storage`**).
2. Open **ISO Images → Upload**.
3. Choose the Debian 13 ISO file from your computer and click **Upload**.
4. Wait for the progress bar to finish; the ISO appears in the list.

Large ISOs can also be copied over SSH with `scp`:

```bash
scp debian-13.0.0-amd64-netinst.iso root@192.168.1.10:/var/lib/vz/template/iso/
```

## Step 3 — Verify the ISO Is Available

```bash
pvesm list local --content iso
# or
ls -lh /var/lib/vz/template/iso/
```

In the web UI, the ISO should be listed under **Storage → local (or hdd-storage) → ISO Images** and selectable when creating a VM.

## Best Practice: Eject the ISO After Install

Once Debian 13 is installed, remove the installation media from the VM (**VM → Hardware → CD/DVD Drive → None**) so the guest always boots from its virtual hard disk rather than the installer ISO.

## Next Steps

- [Debian 13 VM Setup](../debian/vm-setup.md)
