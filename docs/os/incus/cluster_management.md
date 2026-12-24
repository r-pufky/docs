# Cluster Management
Only install/upgrade one cluster node at a time. Configure all nodes
homogeneously.

## Initial Cluster Node

``` bash
incus admin init  # --preseed < preseed.yml to import existing configuration.
Would you like to use clustering? (yes/no) [default=no]: yes

# FRR Cluster network.
What IP address or DNS name should be used to reach this server? [default=10.11.11.10]:

Are you joining an existing cluster? (yes/no) [default=no]: no
What member name should be used to identify this server in the cluster? [default=hv1]:

# Configure storage pools separately.
Do you want to configure a new local storage pool? (yes/no) [default=yes]: no
Do you want to configure a new remote storage pool? (yes/no) [default=no]: no

# Initial interface to host instances on (not cluster network).
Would you like to use an existing bridge or host interface? (yes/no) [default=no]: yes
Name of the existing bridge or host interface: vmbr0
Would you like stale cached images to be updated automatically? (yes/no) [default=yes]: yes
Would you like a YAML "init" preseed to be printed? (yes/no) [default=no]: no

incus admin init --dump  # Display the preseed configuration.
incus cluster list  # Shows all connected nodes.
```

## Joining Additional Nodes

``` bash
# On existing cluster node.
incus cluster add {NAME}

# On joining node.
incus config set core.https_address=10.11.11.10:8443

# TODO: document when executed.
# Joining a cluster wipes any local pre-existing configuration.
incus admin init  # Yes to clustering/joining.
incus cluster list  # Should show all connected nodes.
```

## Reset Cluster

!!! danger "Data destructive."

``` bash
systemctl stop incus.service incus.socket
rm -rf /var/lib/incus  # All state and storage pools will be deleted.
systemctl start incus.service incus.socket
incus admin init
```

## Storage
Create both local LVM and NFS storage pools.

!!! important "Important concept"
    **Storage** pools are managed by Incus and used to host container and VM
    filesystems. Do **NOT** place user data in these locations.

!!! warning "Adding cluster nodes will update existing pools"
    Adding Incus cluster nodes with **incus admin init** will automatically
    update existing storage pools with the new member provided the target
    locations exist. This is preferred over rebind mounts and symlinks.

    Always ensure new directories are created.

    Any manually managed storage pools outside of this process must migrate
    user data and re-create the storage pools with the specified nodes.

### Local LVM
Setup local LVM for block devices requiring high IOPS. Explicitly set as
non-default device.

``` bash
# Identify disk for LVM.
lsblk
⋮ NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
⋮ sr0          11:0    1 1024M  1 rom
⋮ zram0       254:0    0    8G  0 disk [SWAP]
⋮ nvme0n1     259:0    0  1.8T  0 disk
⋮ ├─nvme0n1p1 259:1    0  976M  0 part /boot/efi
⋮ └─nvme0n1p2 259:2    0 46.6G  0 part /

# Create GPT partition with rest of space.
parted -a optimal /dev/nvme0n1
⋮ ...
⋮ Number  Start   End     Size    File system  Name  Flags
⋮         17.4kB  1049kB  1031kB  Free Space
⋮  1      1049kB  1024MB  1023MB  fat32              boot, esp
⋮  2      1024MB  51.0GB  50.0GB  ext4
⋮         51.0GB  2000GB  1949GB  Free Space

# Use 'Start' in Free Space and allocate 100% to LVM.
mkpart incus-lvm 51.0GB 100%
set 3 lvm on
print
⋮ ...
⋮ Number  Start   End     Size    File system  Name       Flags
⋮         17.4kB  1049kB  1031kB  Free Space
⋮  1      1049kB  1024MB  1023MB  fat32                   boot, esp
⋮  2      1024MB  51.0GB  50.0GB  ext4
⋮  3      51.0GB  2000GB  1949GB               incus-lvm  lvm

quit

# Refresh partition map.
partprobe /dev/nvme0n1
lsblk /dev/nvme0n1
⋮ NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
⋮ nvme0n1     259:0    0  1.8T  0 disk
⋮ ├─nvme0n1p1 259:1    0  976M  0 part /boot/efi
⋮ ├─nvme0n1p2 259:2    0 46.6G  0 part /
⋮ └─nvme0n1p3 259:3    0  1.8T  0 part

# Create LVM storage pool (incus manages provisioning).
incus storage create local lvm source=/dev/nvme0n1p3
incus storage list
⋮ local │ lvm │ │ 0 │ CREATED
lvs
⋮ LV            VG    Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
⋮ IncusThinPool local twi-a-tz-- 1.77t             0.00   10.41=
```

### NFS
Setup NFS dir for standard block devices. Explicitly set as default device.

``` bash
# Add NFS mounts to fstab.
vim /etc/fstab
sudo systemctl daemon-reload
sudo mount -a

# Update Incus service to required NFS before starting.
systemctl edit incus.service  # /etc/systemd/system/incus.service.d/override.conf
⋮ [Unit]
⋮ RequiresMountsFor=/d/incus

systemctl daemon-reload
systemctl show -p RequiresMountsFor incus.service
systemctl restart incus.service

# Create per-node 'default' storage pools on NFS mounts.
mkdir -p /d/incus/pools/hv{1,2,3}

# Repeat for each added node.
incus storage create --target=hv1 default dir source=/d/incus/pools/hv1

# Create the pool. 'incus admin init' will prompt to specify dir source when
# joining a node.
incus storage create default dir
incus cluster list
incus storage list  # Shows 'pools' as dir.

# Containers/VMs can be created directly on the pool.
incus launch images:alpine/3.21 test-node1 --target=hv1 -s local  # LVM
incus launch images:alpine/3.21 test-node2 --target=hv1 -s default  # NFS
incus list
```

### Relocate Backups/Images to NFS.
Offload backup and image storage to NFS via dir storage mapping.

``` bash
mkdir -p /d/incus/var

# Repeat for each added node.
incus storage create incus-var dir source=/d/incus/var_lib --target=hv1

# Create the pool. 'incus admin init' will prompt to specify dir source when
# joining a node.
incus storage create incus-var dir

# Create separate volumes for each node.
incus storage volume create incus-var backups-hv1
incus storage volume create incus-var images-hv1

# Bind each cluster node to dedicated volumes.
incus config set storage.backups_volume=incus-var/backups-hv1 --target=hv1
incus config set storage.images_volume=incus-var/images-hv1 --target=hv1

# Confirm storage is relocated.
incus config show
incus storage volume list incus-var
```

## Default Cluster Profile
Define default options for any instances that do not explicitly set options.

``` bash
# Default cluster interface to use.
incus profile device set default eth0 nictype=bridged parent=vmbr0 vlan=5

# Default cluster storage to use.
incus profile device add default root disk path=/ pool=default

# Update description.
incus profile edit default

# Newly created instances will have bridged eth0 network with root disk on
# default (NFS) disk store.
```

## Instance Resource Usage

``` bash
# Show detailed snapshot
incus info xplex

# Show CPU, Memory, Disk Use
incus top --refresh 10
```
