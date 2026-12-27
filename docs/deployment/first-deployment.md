# First Deployment — K3s on Debian

Notes from the first Kubernetes deployment on the Debian guest running inside Proxmox. K3s was chosen as a lightweight, single-binary Kubernetes distribution suitable for a homelab VM.

## Steps Taken

1. Installed K3s using the official install script:

```bash
curl -sfL https://get.k3s.io | sh -
```

2. Checked that the K3s service is running:

```bash
systemctl status k3s
```

3. Created a `.kube` directory in the user's home directory and copied the generated K3s kubeconfig into it:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
```

4. Adjusted ownership so `kubectl` can read the config without `sudo`:

```bash
sudo chown $(id -u):$(id -g) ~/.kube/config
```

5. Tested cluster access:

```bash
kubectl get nodes
```

6. `kubectl` still required `sudo`, so `KUBECONFIG` was exported at the bottom of `~/.bashrc`:

```bash
export KUBECONFIG=~/.kube/config
```

7. Reloaded the shell configuration:

```bash
source ~/.bashrc
```

8. Verified again with `kubectl get nodes` — the node now shows as `Ready` without `sudo`.

## Notes

- `/etc/rancher/k3s/k3s.yaml` is owned by `root` with restrictive permissions; copying it and fixing ownership is what allows non-root `kubectl` usage.
- For a dedicated admin workstation, copy `k3s.yaml` off the VM, replace `127.0.0.1` in the `server:` field with the VM's LAN IP, and set `KUBECONFIG` locally.

## Related

- [Debian 13 VM Setup](../debian/vm-setup.md)
