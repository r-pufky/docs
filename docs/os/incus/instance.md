# Instance

!!! tip "Instances"
    Incus refers to VMs, system containers, and app containers as
    **instances**.

!!! success "Use Profiles"
    Place specific settings into an [instance profile][a] and use
    [generic profiles][a] for common settings across instances.

    This makes instances easily reproducible.

## VM

Create base VM with a secondary data disk.
``` bash
# Create a 15GiB data disk block device.
incus storage volume create default mox-data size=15GiB --type=block --target=hv2

# Create a mail profile using data disk and NIC.
incus profile create mail
incus profile set mail --property description="Mox app data (RW)"
incus profile set mail user.tags core
incus profile device add mail data disk pool=default source=mox-data
incus profile device add mail eth0 nic \
  nictype=bridged \
  parent=vmbr0 \
  vlan=5 \
  hwaddr=02:09:BE:CA:AC:47

# Launch the VM on the cluster node with the disk
incus storage volume list default
⋮custom │ mox-data │ │ block │ 1 │ hv2

incus launch hv:debian-13 mail --vm --target=hv2 \
  --profile default \
  --profile mail \
  --profile v.c4m4
```

Confirm incus-agent is installed by opening a shell. Manually [install][b] if
required.
``` bash
incus shell mail
```

Add 15GiB disk to fstab and format ext4. This also may be done through
cloud-init and is standard linux FS mounting.

``` bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
⋮sdb      15G disk                   QEMU HARDDISK
ls -l /dev/disk/by-id/
⋮lrwxrwxrwx 1 root root 10 Dec 29 04:17 964700f8-3fe9-483f-813f-5af64b1477c3 -> ../../sdb

mkfs.ext4 -L mox-data /dev/sdb
mkdir -p /var/opt/mox
mount -o defaults,noatime /dev/sdb /var/opt/mox

vim /etc/fstab  # Use UUID or LABEL.
⋮UUID=964700f8-3fe9-483f-813f-5af64b1477c3 /var/opt/mox ext4 defaults,noatime 0 2
⋮LABEL=mox-data /var/opt/mox ext4 defaults,noatime 0 2
systemctl daemon-reload
mount -a
```

Base images are minimal.
``` bash
# The base debian image is minimal.
apt install ssh
```

### Add Dir Mount
Dir mounts are mounted via virtiofs / incus-agent.

``` bash
# No formatting needed. Passthrough to underlying FS.
incus storage volume create default mox-data size=15GiB
incus profile create vm-mox
incus profile device add vm-mox mox-disk disk pool=default source=mox-data path=/opt/mox
```

### Add Block Device

``` bash
incus storage volume create default mox-data --type=block size=15GiB
incus profile create vm-mox
incus profile device add vm-mox mox-disk disk pool=default source=mox-data
```

## Container

### Create a container using base debian image
``` bash
incus launch images:debian/13 app \
    --target hv3 \
    --profile default \
    --profile plex \
    --profile gpu \
    --profile idmap.media \
    --profile m.art_media.ro \
    --profile m.music_final.ro
```

### Show Container Logs

``` bash
incus console {NAME} --show-log
```

### Rebuild container from new image

``` bash
incus stop {NAME}
incus rebuild {REMOTE}:{IMAGE} {NAME} --force
incus start {NAME}
```

## Reference[^1]
[^1]: https://linuxcontainers.org/incus/docs/main/howto/instances_create

[a]: profile.md
[b]: cluster/migration.md#post-migration-cleanup
