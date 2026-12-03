# Base system configuration

Foundational OS tasks executed across all nodes before container runtime and Kubernetes packages are installed.

## Tasks overview (`system_settings.yml`)

1. **Kernel modules:**
   - Loads `overlay` and `br_netfilter` modules immediately via `modprobe` and persists them in `/etc/modules-load.d/containerd.conf` or `/etc/modules-load.d/crio.conf`.
   - On RHEL 10+, `br_netfilter` is not in the base kernel. The play installs `kernel-modules-extra` matching the running kernel and `iptables-nft` (the host `iptables` binary is absent by default). Offline installs must include both packages in the bundle, or the play fails early.

2. **Sysctl network routing:**
   - Configures `/etc/sysctl.d/kubernetes.conf` with:
     ```ini
     net.bridge.bridge-nf-call-ip6tables = 1
     net.bridge.bridge-nf-call-iptables = 1
     net.ipv4.ip_forward = 1
     ```
   - Reloads settings via `sysctl --system`.

3. **Swap deactivation:**
   - Runs `swapoff -a`.
   - Comments out swap entries in `/etc/fstab` to persist across reboots.
   - On Fedora/RHEL/CentOS/Rocky distributions, uninstalls `zram-generator-defaults` if present.

4. **Firewall service and ports:**
   - Ensures `firewalld` (RHEL/Rocky/Fedora) or `ufw` (Debian/Ubuntu) is enabled and running when `firewall_enabled: true`.
   - Opens Kubernetes API, etcd, kubelet, and CNI ports.
