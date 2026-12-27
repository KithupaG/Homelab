# Server Performance Metrics Script

`scripts/monitoring/server-stats.sh` collects key performance metrics from a Linux server in a single terminal output.

## Metrics Collected

- CPU usage (%)
- Memory usage (used vs. total)
- Disk usage for the root filesystem
- Top 5 CPU-consuming processes
- Top 5 memory-consuming processes
- Stretch goal helper functions included in the script: OS version, uptime, load average, logged-in users, and failed login attempts (not called by default)

## Usage

```bash
git clone https://github.com/KithupaG/Homelab.git
cd Homelab/scripts/monitoring
chmod +x server-stats.sh
./server-stats.sh
```

## Notes

- Tested on Ubuntu 22.04; also works on Debian 13 with the standard `procps`, `coreutils`, and `gawk` packages installed.
- The `additional_stats` helper reads `/var/log/auth.log`, which exists on Debian/Ubuntu; uncomment its call in the script if you want those extra fields.

## Sample Output

![Server stats output](https://github.com/user-attachments/assets/fef86ad8-6869-4c35-8fa1-c026b83c0896)

## Related

- [Debian 13 VM Setup](../debian/vm-setup.md)
