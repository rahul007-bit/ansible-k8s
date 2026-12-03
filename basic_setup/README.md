# Base system configuration

Foundational OS tasks executed across all nodes before container runtime and Kubernetes packages are installed.

## Tasks overview (`system_settings.yml`)

1. **Kernel modules:**
   - Persists `overlay`, `br_netfilter` and `vxlan` in `/etc/modules-load.d/kubernetes.conf`.
   - Loading them with `modprobe` (and `sysctl --system`) happens in `tasks/network_kernel_modules.yml`, which `create_k8s.yml` runs right after the Kubernetes packages are installed.
   - On RHEL 10+, `br_netfilter` is not in the base kernel and the `iptables` binary is absent by default. Online installs get `kernel-modules-extra` (matching the running kernel) and `iptables-nft` through dnf. Offline installs take them from the bundle like every other RPM, so the bundle's `rpms/` must contain `kernel-modules-extra` for the exact running kernel and `iptables-nft` with its dependencies. Otherwise the play fails and names the missing package.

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
