# [Incus][a]
Incus is a next-generation system container, application container, and virtual
machine manager.

It provides a user experience similar to that of a public cloud. With it, you
can easily mix and match both containers and virtual machines, sharing the same
underlying storage and network.

!!! info "Treated as an OS"
    Incus can be deployed on a majority of operating systems as well as it's
    own IncusOS distribution. Deploying on other base systems enables the use
    of ZFS and NFS backed storage while provided modern API driven
    configuration.

## Setup
Only install/upgrade one cluster node at a time. Configure all nodes
homogeneously.

### Install
Install assumes a [Debian Trixie][b] installation. [Add Repository][c] and
install Incus.

``` bash
apt install curl gpg vim
sudo curl -fsSL https://pkgs.zabbly.com/key.asc -o /etc/apt/keyrings/zabbly.asc
```

!!! abstract "/etc/apt/sources.list.d/zabbly.sources"
    0644 root:root

    ``` yaml
    Enabled: yes
    Types: deb
    URIs: https://pkgs.zabbly.com/incus/stable
    Suites: trixie
    Components: main
    Architectures: amd64
    Signed-By: /etc/apt/keyrings/zabbly.asc
    ```

``` bash
apt update && apt install incus

# Install only the client for remote management.
apt install incus-client
# Install the default WebUI (not needed).
apt install incus-ui-canonical
```

### 7.3 Kernel
The 7.3 Kernel provides much better scheduling and support for virtualization.
Pin kernel to 7.3 until Debian Forky is released.

!!! abstract "/etc/apt/sources.list.d/trixie-backports.sources"
    0644 root:root

    ``` yaml
    Types: deb
    URIs: https://deb.debian.org/debian
    Suites: trixie-backports
    Components: main contrib non-free non-free-firmware
    Signed-by: /usr/share/keyrings/debian-archive-keyring.gpg
    ```

!!! abstract "/etc/apt/preferences.d/99-trixie-backports-kernel"
    0644 root: root

    ``` yaml
    Package: *
    Pin: release n=trixie-backports
    Pin-Priority: -10

    Package: linux-image-* linux-headers-* linux-kbuild-* linux-base-* linux-modules-* linux-binary-*
    Pin: release n=trixie-backports
    Pin-Priority: 500
    ```

``` bash
apt update
# Confirm 7.3 with 500 priority equal to deb security.
apt cache policy linux-image-amd64

# Trigger new kernel install, any missing dependencies will cause failures.
apt upgrade
```

### Base Networking
Use bonded interface (only the first adapter) for management IP.

``` bash
nano /etc/network/interfaces  # No network - vim not installed.
systemctl restart networking
ping google.com
apt install vim
```

Remaining configuration may be done vis SSH (easier for copying). Leave console
open for easy rescue if networking get mis-configured.

### Enable IOMMU and Passthrough Virtualization

!!! bug "IMMOU is enabled by default"
    [AMD automatically enables IMMOU, Intel CPU's are automatically enabled on
    Kernels 6.8+][j].

    **amd_iommu=on** and **intel_iommu=on** are no longer needed.

    Confirm this is the case on next major PVE release and update instructions.

=== "AMD"

    !!! abstract "/etc/default/grub"
        0644 root:root

        ``` ini
        # IOMMU & SVM enabled in BIOS.
        GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt"
        ```

=== "Intel"

    !!! abstract "/etc/default/grub"
        0644 root:root

        ``` ini
        # IOMMU & VT-d enabled in BIOS.
        GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt"
        ```

``` bash
# Remove legacy module configs (future Debian releases will remove these).
rm /etc/modules-load.d/modules.conf  # Remove symlink to /etc/modules.
rm /etc/modules

update-grub
reboot
```

### [Packages][b]
Comment out original sources as needed.

!!! abstract "/etc/apt/sources.list.d/debian.sources"
    0644 root:root

    ``` yaml
    Types: deb
    URIs: http://deb.debian.org/debian/
    Suites: trixie trixie-updates
    Components: main contrib non-free-firmware
    Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

    Types: deb
    URIs: http://security.debian.org/debian-security/
    Suites: trixie-security
    Components: main contrib non-free-firmware
    Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
    ```

``` bash
apt modernize-sources
apt update
apt dist-upgrade
```

#### Update Microcode
Trixie+ base should now include firmware by default.

=== "AMD"

    ``` bash
    apt install amd64-microcode
    grep microcode /proc/cpuinfo
    ```

=== "Intel"

    ``` bash
    apt install intel-microcode
    grep microcode /proc/cpuinfo
    ```

## Networking
Update interfaces definitions as needed for new/upgrade installs, including
ansible inventory.

### /etc/network/interfaces

``` bash
cp /etc/network/interfaces /etc/network/interfaces.orig

# Previous config may be transferred and updated.
vim /etc/network/interfaces
```

!!! info "post-up restart for FRR service not needed in PVE9+"
    Bug has been resolved and service is automatically trigger on refresh.

### FRR

#### [Fabricd][c]
Cluster traffic setup with simple routed direct mech networking using fabricd.
PVE9+ enables FRR by default.


!!! warning
    FRR does **not** need `post-up /usr/bin/systemctl restart frr.service` as
    of **PVE9+/Trixie**. Issue has been resolve in base OS and will cause
    hard-locks during boot requiring console access to resolve.

```bash
# Get Interface Addresses.
apt install frr pciutils  # lspci now in pciutils.
ls -l /sys/class/net
lspci
lspci -nn
lspci -k
```

!!! info "Example Cluster Network"
    Do **NOT** blindly copy FRR configuration. Network configuration provided
    for a anonymized working example that uses **is-is** routing, subnet for
    area ID, and IP address with padding for system identifier.

    Ensure network is not an existing routed VLAN on router/switches or
    requests will be routed instead of sent via links (VLAN may be defined and
    exist but no interfaces should be defined to use them or serve DHCP/DNS).

    See references for detailed FRR configuration.

!!! abstract "/etc/frr/daemons"
    0640 frr:frr

    ``` ini
      fabricd=yes  # Other FRR daemons already enabled in PVE9+.
    ```

=== "Node 1"

    !!! abstract "/etc/frr/frr.conf"
        0640 frr:frr

        ``` ini
        # Or copy from existing backup.
        network_frr_config: |
          frr defaults traditional
          hostname node1
          log syslog warning
          ip forwarding
          no ipv6 forwarding
          service integrated-vtysh-config
          !
          interface lo
           ip address 10.11.11.10/32
           ip router openfabric 1
           openfabric passive
          !
          interface nic4
           ip router openfabric 1
           openfabric csnp-interval 2
           openfabric hello-interval 1
           openfabric hello-multiplier 2
          !
          interface nic5
           ip router openfabric 1
           openfabric csnp-interval 2
           openfabric hello-interval 1
           openfabric hello-multiplier 2
          !
          line vty
          !
          router openfabric 1
           net 49.0011.0010.1111.0010.00
           lsp-gen-interval 1
           max-lsp-lifetime 600
           lsp-refresh-interval 180
        ```

=== "Node 2"

    !!! abstract "/etc/frr/frr.conf"
        0640 frr:frr

        ``` ini
        # Or copy from existing backup.
        network_frr_config: |
          frr defaults traditional
          hostname node2
          log syslog warning
          ip forwarding
          no ipv6 forwarding
          service integrated-vtysh-config
          !
          interface lo
           ip address 10.11.11.20/32
           ip router openfabric 1
           openfabric passive
          !
          interface nic4
           ip router openfabric 1
           openfabric csnp-interval 2
           openfabric hello-interval 1
           openfabric hello-multiplier 2
          !
          interface nic5
           ip router openfabric 1
           openfabric csnp-interval 2
           openfabric hello-interval 1
           openfabric hello-multiplier 2
          !
          line vty
          !
          router openfabric 1
           net 49.0011.0010.1111.0020.00
           lsp-gen-interval 1
           max-lsp-lifetime 600
           lsp-refresh-interval 180
        ```

``` bash
# Confirm FRR configured correctly.
systemctl restart frr.service  # FRR non-root. Config must be owned by FRR.
systemctl enable frr.service
vtysh -c "show openfabric topology"

# Restart Networking; may take up to 1 minute over SSH.
systemctl restart networking
reboot
```

### Mounted Cluster Pools
Shared cluster pools over NFS to provide shared storage and migration between
cluster nodes.

``` bash
# Stop service, migrate data to NFS and mount.
systemctl stop incus.service incus.socket

# Backups.
/var/lib/incus/backups

# VM/Container images.
/var/lib/incus/images

# Storage pools (only for dir with no_root_squash).
/var/lib/incus/storage-pools/{NAME}

# Add paths to incus service dependencies.
systemctl edit incus.service
> [Unit]
> RequiresMountsFor=/var/lib/incus/backups
> RequiresMountsFor=/var/lib/incus/images
> RequiresMountsFor=/var/lib/incus/storage-pools/{NAME}

systemctl start incus.service incus.socket
```

## Create Cluster
TBD.

[a]: https://linuxcontainers.org/incus
[b]: ../debian/README.md
[c]: https://github.com/zabbly/incus
