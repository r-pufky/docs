# Install
Install assumes using [Debian Trixie][a] base OS.

!!! info "All commands assume sudo or root user"

 Partition | Size | Purpose
-----------|------|---------
 /boot/efi | 1GB  | UEFI boot.
 /         | 50GB | Root Debian install; temporary image space before importing into pool.
 LVM       | *    | Fastest block storage. May use ZFS/BTRFS locally for additional capabilities.
 SWAP      | 8GB  | Use ZRAM (no disk).

!!! abstract "Install Options"
    * Option: **Install**
    * Langauge: **English**
    * Country: **United States**
    * Keymap: **American English**
    * Primary Network Interface: **{NIC}**
    * Hostname: **HV{X}**
    * Domain: **exmaple.com**
    * Root password: **{DISABLE}**
    * User: **{USER}**
    * Timezone: **{TZ}**
    * Partition: **Guided - Use Entire Disk** (see below)
        * Partitioning Scheme: **All files in one partition**

!!! abstract "Partition Configuration"
    Incus LVM will be setup to use free space as a isolated LVM for instance
    block devices. **ZRAM** will be use for swap after install.

    * **Remove** generated **root** and **swap** partitions.

     Space | Type | Purpose
    -------|------|---------
    ~1MB   | FREE SPACE | Offset for EFI partition (keep).
    1GB | ESP | EFI system partition (keep).
    50GB | ext4 | / disk (align to beginning, defaults).

    **Ignore** no-swap warning. ZRAM will be used after install.

!!! abstract "Finalize Install"
    * Scan additional media: **NO**
    * Debian Mirror Country: **United State**
    * Debian Mirror: **deb.debian.org**
    * HTTP Proxy: **None**
    * Popularity Contest: **No**
    * Software Selection: **SSH Server, Standard system utilities**
    * Reboot

``` bash
# Setup base editors for configuration
echo "export VISUAL=vim" >> /root/.bashrc
echo 'export EDITOR="$VISUAL"' >> /root/.bashrc

apt install vim curl gpg
apt modernize-sources
```

## Sources
Add Incus sources and use Kernel 7.3+.

!!! tip "Kernel 7.3+ provides much better scheduling and support for virtualization"
    Revert to standard Kernel in Debian Forky.

!!! abstract "/etc/apt/sources.list.d/debian.sources"
    0644 root:root

    ``` yaml
    Types: deb
    URIs: http://deb.debian.org/debian/
    Suites: trixie trixie-updates
    Components: main contrib non-free non-free-firmware
    Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
    ```

!!! abstract "/etc/apt/sources.list.d/debian-security.sources"
    0644 root:root

    ``` yaml
    Types: deb
    URIs: http://security.debian.org/debian-security/
    Suites: trixie-security
    Components: main contrib non-free non-free-firmware
    Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
    ```

!!! abstract "/etc/apt/sources.list.d/debian-backports.sources"
    0644 root:root

    ``` yaml
    Types: deb
    URIs: https://deb.debian.org/debian
    Suites: trixie-backports
    Components: main contrib non-free non-free-firmware
    Signed-by: /usr/share/keyrings/debian-archive-keyring.gpg
    ```

!!! abstract "/etc/apt/preferences.d/98-trixie-keep-non-kernel"
    0644 root: root

    ``` yaml
    # All non-kernel packages use Debian Trixie.
    Package: *
    Pin: release n=trixie-backports
    Pin-Priority: -10
    ```

!!! abstract "/etc/apt/preferences.d/99-trixie-backports-kernel"
    0644 root: root

    ``` yaml
    # Pin kernel packages to trixie-backports.
    Package: linux-base linux-image-* linux-headers-* linux-kbuild-* linux-base-* linux-modules-* linux-binary-*
    Pin: release n=trixie-backports
    Pin-Priority: 500
    ```

``` bash
# Confirm 7.3 with 500 priority equal to deb security.
apt update
apt-cache policy linux-image-amd64

# Trigger new kernel install, any missing dependencies will cause failures.
apt dist-upgrade

# Trixie+ includes microcode updates.
grep microcode /proc/cpuinfo

# Some hardware requires additional firmware to be installed, check dmesg.
apt install firmware-mediatek
reboot
apt autoremove

# Kernels 6.8+ automatically enable IOMMU (confirm enabled).
ls /sys/class/iommu
⋮ ivhd0  # IOMMU device list.
```

### [Incus][b]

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
sudo curl -fsSL https://pkgs.zabbly.com/key.asc -o /etc/apt/keyrings/zabbly.asc

apt update && apt install incus lvm2 thin-provisioning-tools

apt install incus-client  # Client for remote management (not needed).
apt install incus-ui-canonical  # WebUI (not needed).
apt install incus-extra  # Extra tools (optional).
```

## [ZRAM][g]
Use compressed RAM for SWAP instead of disk. RAM only used when SWAP is needed.

``` bash
apt install systemd-zram-generator
```

!!! abstract "/etc/systemd/zram-generator.conf.d/override.conf"
    0644 root:root

    ``` bash
    [zram0]
    zram-size = 8192
    compression-algorithm = zstd
    swap-priority = 100
    ```

``` bash
systemctl daemon-reload
systemctl start dev-zram0.swap

# Confirm device is active.
zramctl
⋮ NAME       ALGORITHM DISKSIZE DATA COMPR TOTAL STREAMS MOUNTPOINT
⋮ /dev/zram0 zstd            8G   4K   64B   20K         [SWAP]
swapon --show
⋮ NAME       TYPE      SIZE USED PRIO
⋮ /dev/zram0 partition   8G   0B  100
```

## System Limits
Modify default Debian system limits for serving instances.

!!! abstract "/etc/sysctl.d/90-incus.conf"
    0644 root:root

    ``` bash
    fs.aio-max-nr = 524288
    fs.inotify.max_queued_events = 1048576
    fs.inotify.max_user_instances = 1048576
    fs.inotify.max_user_watches = 4194304
    kernel.dmesg_restrict = 1
    kernel.keys.maxbytes = 2000000
    kernel.keys.maxkeys = 2000
    net.core.bpf_jit_limit = 1000000000
    net.ipv4.neigh.default.gc_thresh3 = 8192
    net.ipv6.neigh.default.gc_thresh3 = 8192
    vm.max_map_count = 262144
    # Enable TCP BBR.
    net.core.default_qdisc = fq
    net.ipv4.tcp_congestion_control = bbr
    # Prioritize keeping VM memory in RAM until full.
    # Use 10 for ZRAM, or 1 for traditional swap.
    vm.swappiness = 10
    ```

``` bash
sysctl -p /etc/sysctl.d/90-incus.conf  # Reload settings.
```

!!! abstract "/etc/security/limits.d/90-incus.conf"
    0644 root:root

    ``` bash
    # Automatically set in incus.service for Trixie. Explicitly define for
    # clarity for non-systemd services.
    *    soft nofile  1048576
    *    hard nofile  1048576
    root soft nofile  1048576
    root hard nofile  1048576
    *    soft memlock unlimited
    *    hard memlock unlimited
    root soft memlock unlimited
    root hard memlock unlimited
    ```

## FRR (Optional)
Intra-cluster traffic setup with simple routed direct mesh networking using
[fabricd][c]. Highly recommend dedicated links for intra-cluster traffic.

!!! warning
    FRR does **not** need `post-up /usr/bin/systemctl restart frr.service` as
    of **Trixie**. Issue has been resolve in base OS and will cause hard-locks
    during boot requiring console access to resolve.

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
    bgpd=yes
    bfdd=yes
    fabricd=yes

    vtysh_enable=yes
    zebra_options='-A 127.0.0.1 -s 90000000'
    mgmtd_options='-A 127.0.0.1'
    bgpd_options='-A 127.0.0.1'
    ospfd_options='-A 127.0.0.1'
    ospf6d_options='-A ::1'
    ripd_options='-A 127.0.0.1'
    ripngd_options='-A ::1'
    isisd_options='-A ::1'
    pimd_options='-A 127.0.0.1'
    pim6d_options='-A ::1'
    ldpd_options='-A 127.0.0.1'
    nhrpd_options='-A 127.0.0.1'
    eigrpd_options='-A 127.0.0.1'
    babeld_options='-A 127.0.0.1'
    sharpd_options='-A 127.0.0.1'
    pbrd_options='-A 127.0.0.1'
    staticd_options='-A 127.0.0.1'
    bfdd_options='-A 127.0.0.1'
    fabricd_options='-A 127.0.0.1'
    vrrpd_options='-A 127.0.0.1'
    pathd_options='-A 127.0.0.1'
    frr_profile='traditional'
    MAX_FDS=1024
    FRR_NO_ROOT=no
    ```

=== "Node 1"

    !!! abstract "/etc/frr/frr.conf"
        0640 frr:frr

        ``` ini
        # Or copy from existing backup.
        network_frr_config: |
          frr defaults traditional
          hostname hv1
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
          interface {NIC}
           ip router openfabric 1
           openfabric csnp-interval 2
           openfabric hello-interval 1
           openfabric hello-multiplier 2
          !
          interface {NIC}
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
          hostname hv2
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
          interface {NIC}
           ip router openfabric 1
           openfabric csnp-interval 2
           openfabric hello-interval 1
           openfabric hello-multiplier 2
          !
          interface {NIC}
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
⋮Area 1:
⋮IS-IS paths to level-2 routers that speak IP
⋮ Vertex          Type         Metric  Next-Hop  Interface  Parent
⋮ ------------------------------------------------------------------
⋮ hv2
⋮ 10.11.11.20/32  IP internal  0                            hv2(4)
⋮ hv1             TE-IS        10      hv1       enp7s0f0   hv2(4)
⋮ hv3             TE-IS        10      hv3       enp7s0f1   hv2(4)
⋮ 10.11.11.10/32  IP TE        20      hv1       enp7s0f0   hv1(4)
⋮ 10.11.11.30/32  IP TE        20      hv3       enp7s0f1   hv3(4)
⋮
⋮
⋮IS-IS paths to level-2 routers with hop-by-hop metric
⋮ Vertex  Type  Metric  Next-Hop  Interface  Parent

# Restart Networking; may take up to 1 minute over SSH.
systemctl restart networking
reboot
```

## Confirm
Check these options before [provisioning][d]. [Provisioning][d] assumes all
underlying systems have been configured. They may be created afterwards.

* Networking configuration finalized.
* [NFS][e]/[ZFS][f] mounts setup.
* Orchestration setup.

[a]: ../../debian/README.md
[b]: https://github.com/zabbly/incus
[c]: https://pve.proxmox.com/wiki/Full_Mesh_Network_for_Ceph_Server#Routed_Setup_(Simple)
[d]: provision.md
[e]: ../../../filesystem/nfs/README.md
[f]: ../../../filesystem/zfs/README.md
[g]: https://github.com/systemd/zram-generator
