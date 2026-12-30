# Storage
!!! success "Create a Storage Plan"
    Modifying a local storage pool after creation generally involves attaching
    a new storage pool and migrating data.

!!! important "Important concept"
    **Storage** pools are managed by Incus and used to host container and VM
    filesystems. Do **NOT** place user data in these locations.

!!! warning "NFS dir mounts are considered **local** dir storage"

### Local (LVM)
Setup local LVM for block devices requiring high IOPS. Explicitly set as
non-default device.

``` bash
# Identify disk for LVM.
lsblk
⋮NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
⋮sr0          11:0    1 1024M  1 rom
⋮zram0       254:0    0    8G  0 disk [SWAP]
⋮nvme0n1     259:0    0  1.8T  0 disk
⋮├─nvme0n1p1 259:1    0  976M  0 part /boot/efi
⋮└─nvme0n1p2 259:2    0 46.6G  0 part /

# Create GPT partition with rest of space.
parted -a optimal /dev/nvme0n1
print
⋮...
⋮Number  Start   End     Size    File system  Name  Flags
⋮        17.4kB  1049kB  1031kB  Free Space
⋮ 1      1049kB  1024MB  1023MB  fat32              boot, esp
⋮ 2      1024MB  51.0GB  50.0GB  ext4
⋮        51.0GB  2000GB  1949GB  Free Space

# Use 'Start' in Free Space and allocate 100% to LVM.
mkpart incus-lvm 51.0GB 100%
set 3 lvm on
print
⋮...
⋮Number  Start   End     Size    File system  Name       Flags
⋮        17.4kB  1049kB  1031kB  Free Space
⋮ 1      1049kB  1024MB  1023MB  fat32                   boot, esp
⋮ 2      1024MB  51.0GB  50.0GB  ext4
⋮ 3      51.0GB  2000GB  1949GB               incus-lvm  lvm

quit

# Refresh partition map.
partprobe /dev/nvme0n1
lsblk /dev/nvme0n1
⋮NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
⋮nvme0n1     259:0    0  1.8T  0 disk
⋮├─nvme0n1p1 259:1    0  976M  0 part /boot/efi
⋮├─nvme0n1p2 259:2    0 46.6G  0 part /
⋮└─nvme0n1p3 259:3    0  1.8T  0 part

# Create LVM storage pool (incus manages provisioning).
incus storage create local lvm source=/dev/nvme0n1p3
incus storage list
⋮local lvm   0 CREATED
lvs
⋮LV            VG    Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
⋮IncusThinPool local twi-a-tz-- 1.77t             0.00   10.41=

# Containers/VMs can be created directly on the pool.
incus launch images:alpine/3.21 {NAME} --target=hv1 -s local
```

### Dir mount (NFS)
Setup NFS for standard dir storage. Explicitly set as **default** device.

``` bash
# Add NFS mounts to fstab.
vim /etc/fstab
sudo systemctl daemon-reload
sudo mount -a

# Update Incus service to required NFS before starting.
systemctl edit incus.service  # /etc/systemd/system/incus.service.d/override.conf
⋮[Unit]
⋮RequiresMountsFor=/d/incus

systemctl daemon-reload
systemctl show -p RequiresMountsFor incus.service
systemctl restart incus.service

mkdir -p /d/incus/pools/hv{1,2,3}

# Map default for existing clusters. Remove --target if node has not been
# joined. Repeat for each node.
incus storage create default dir source=/d/incus/pools/hv1 --target=hv1

# Create the pool. Repeat for each node (on each node as it is local).
incus storage create default dir

incus storage list default
⋮default dir   0 CREATED

incus storage volume list default

# Containers/VMs can be created directly on the pool.
incus launch images:alpine/3.21 {NAME} --target=hv1 -s default
```

### Backups/Images to NFS
Offload backup and image storage to NFS via dir storage mapping.

``` bash
mkdir -p /d/incus/data/{hv1,hv2,hv3}

# Map incus-data for existing clusters. Remove --target if node has not been
# joined. Repeat for each node.
incus storage create incus-data dir source=/d/incus/data/hv1 --target=hv1

# Create incus-data pool. Repeat for each node (on each node as it is local).
incus storage volume create incus-data backups-hv1
incus storage volume create incus-data images-hv1

# Bind storage volumes to local storage on each node. Remove --target if node
# has not been joined. Repeat for each node.
incus config set storage.backups_volume=incus-data/backups-hv1 --target=hv1
incus config set storage.images_volume=incus-data/images-hv1 --target=hv1

# Confirm storage is relocated.
incus config show
⋮storage.backups_volume: incus-data/backups-hv1
⋮storage.images_volume: incus-data/images-hv1

incus storage volume list incus-data
```
