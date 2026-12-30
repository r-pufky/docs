# Migration
Assumes migration from PVE.

!!! warning "Pure LXC/QEMU Instances Only"
    PVE OCI technology preview containers **must** be re-created.

    PVE VM's **may** need to be re-created and data manually migrated. Always
    ensure migrated VMs are running without errors before committing
    data-sensitive operations.

Migrations are much simpler and faster when Incus can read exported images
directly from an existing backing store. Alternatively use **SSH** and
**rsync --sparse**.

## [LXC][a]

### Manual

``` bash
# On PVE.
pct stop {CID}

# NFS mount points will automatically be excluded.
vzdump {CID} --dumpdir /tmp --compress zstd

# Date only needs to be changed if creation date is important for you.
date +%s
⋮ 1798086065
```

!!! abstract "/tmp/metadata.yaml"
    0644 root:root

    ``` yaml
     architecture: "x86_64"
     creation_date: 1798086065
     properties:
       os: "Debian"
       release: "trixie"
       description: "Migrated Proxmox CT"
    ```

``` bash
tar -cvf /tmp/{CID}-metadata.tar -C /tmp {CID}-metadata.yaml
```

``` bash
# On Incus.
incus storage list

# Import metadata, rootfs (alias is human readable reference instead of hash).
incus image import /tmp/metadata.tar \
  /tmp/vzdump-lxc-{CID}-*.tar.zst \
  --alias imported-{CID}
incus init imported-{CID} {INSTANCE} \
  --profile default \
  --profile c.c4m4nt \
  --profile music \
  --profile d.cache.rw \
  --profile idmap.media \
  --profile boot.auto \
  --profile boot.delay.5 \
  --profile boot.priority.10 \
  ...

# Apply additional profiles (or re-order).
incus profile add {INSTANCE} c.c4m4nt

# First start may take a few minutes.
incus start {INSTANCE}

# After import the imported image may be deleted.
incus image remove imported-{CID}
```

### Automatic
Streams rootfs over rsync to incus cluster and translates automatically. Setup
[incus-migrate with trust][b] ([detailed instructions][c]).

``` bash
# On PVE mount container rootfs to /var/lib/lxc/{CID}/rootfs.
pct mount {CID}

# Migration (interactive only).
incus-migrate
⋮Please provide Incus server URL: https://10.11.11.10:8443
⋮Certificate fingerprint: {HASH}
⋮ok (y/n)? y
⋮1) Use a certificate token
⋮2) Use an existing TLS authentication certificate
⋮3) Generate a temporary TLS authentication certificate
⋮Please pick an authentication mechanism above: 1
⋮Please provide the certificate token: {TOKEN}
⋮
⋮Remote server:
⋮  Hostname: hv3
⋮  Version: 7.8
# Run migration.

pct umount {CID}
```

``` bash
# On incus apply additional profiles (or re-order).
incus profile add {INSTANCE} c.c4m4nt

# First start may take a few minutes.
incus start {INSTANCE}
```

### Migration Script
Recommend using migration script to automate dumping of containers.

!!! abstract "incus-migrate"
    0755 root:root

    ``` bash
    #!/usr/bin/env bash
    #
    # Automates manual dump and metadata generation process.
    set -euo pipefail

    dump_dir="/d/pve/incus-migration"

    if [[ $# -lt 1 || $# -gt 2 ]]; then
      echo "Usage: ${0} <CID> [DUMP_DIR=${dump_dir}]" >&2
      exit 1
    fi

    cid="${1}"
    dump_dir="${2:-/d/pve/incus-migration}"

    mkdir -p "${dump_dir}"

    vzdump "${cid}" --dumpdir "${dump_dir}" --compress zstd

    creation_date="$(date +%s)"
    metadata_yaml="${dump_dir}/${cid}-metadata.yaml"
    metadata_tar="${dump_dir}/${cid}-metadata.tar"

    cat >"${metadata_yaml}" <<EOF
    architecture: "x86_64"
    creation_date: ${creation_date}
    properties:
      os: "Debian"
      release: "trixie"
      description: "Migrated Proxmox CT"
    EOF

    tar -cvf "${metadata_tar}" -C "${dump_dir}" metadata.yaml
    ```

## VMs

### Prepare VM
VMs **must** be cleaned up before importing.

!!! warning "Windows"
    Install **VirtIO** drivers and shutdown.

!!! warning "Linux"
    Enables VM booting before new NVRAM configuration is applied.

    ``` bash
    # Configure UEFI VMs to use disk instead of NVRAM for UEFI boot.
    grub-install --removable
    ⋮Installing for x86_64-efi platform.
    ⋮Installation finished. No error reported.

    shutdown -h now
    ```

### Manual
Incus uses **raw** disk format internally. Convert **all** existing disks.

!!! tip "Raw disks on directory mounts require no processing"

``` bash
# On PVE.

# .qcow2.
qemu-img convert -p -f qcow2 -O raw \
  /var/lib/vz/images/{VID}/vm-{VID}-disk-0.qcow2 \
  /tmp/vm.raw

# LVM-thin block device.
qemu-img convert -p -f raw -O raw /dev/pve/vm-{VID}-disk-0 /tmp/vm.raw

# ZFS block device.
qemu-img convert -p -f raw -O raw /dev/zvol/rpool/data/vm-{VID}-disk-0 /tmp/vm.raw
```

``` bash
# On Incus.

# Create a bare VM.
incus init {INSTANCE} --empty --vm \
  -c limits.cpu=2 \
  -c limits.memory=4GiB \
  -d root,size=32GiB

# Disable secure boot if VM does not use it.
incus config set {INSTANCE} security.secureboot=false

# Disk: dir/NFS/BTRFS storage pool.
cp --sparse=always /tmp/vm.raw \
  /var/lib/incus/storage-pools/{POOL}/virtual-machines/{INSTANCE}/root.img

# Disk: ZFS block pool.
# Enable device node access, write raw disk, disable device node access.
zfs set volmode=dev {POOL}/virtual-machines/{INSTANCE}.block
dd if=/tmp/vm.raw \
  of=/dev/zvol/{POOL}/virtual-machines/{INSTANCE}.block bs=4M status=progress
zfs set volmode=none {POOL}/virtual-machines/{INSTANCE}.block

# Disk: LVM storage pool.
sudo dd if=/tmp/vm.raw \
  of=/dev/{LVG}/virtual-machines_{INSTANCE}.block bs=4M status=progress
```

``` bash
# Secondary disks create a custom block volume.
incus storage volume create {POOL} {NAME} size={SIZE} type=block

# Overwrite it using steps above and attach it.
incus config device add {INSTANCE} {DEVICE} disk pool={POOL} source={NAME}
```

Run through [post-migration cleanup](#post-migration-cleanup) steps.

### Automatic
Tool will automatically handle disk format conversion and streaming to the
Incus node.

``` bash
# Migration (interactive only).
incus-migrate
⋮Please provide Incus server URL: https://10.11.11.10:8443
⋮Certificate fingerprint: {HASH}
⋮ok (y/n)? y
⋮1) Use a certificate token
⋮2) Use an existing TLS authentication certificate
⋮3) Generate a temporary TLS authentication certificate
⋮Please pick an authentication mechanism above: 1
⋮Please provide the certificate token: {TOKEN}
⋮
⋮Remote server:
⋮  Hostname: hv3
⋮  Version: 7.8
# Run migration.
```

Run through [post-migration cleanup](#post-migration-cleanup) steps.

### Post-Migration Cleanup

1. Confirm boot OK and no disk errors (See [Incus client][d] setup).
    ``` bash
    # Start VM with serial console attached. Watch for bootloader or disk errors.
    incus start {INSTANCE} --console

    # If the console only logs something similar to this, then the VM is setup for
    # VGA console output. Disconnect from console (ctrl+a q).
    ⋮BdsDxe: loading Boot0002 "UEFI QEMU QEMU HARDDISK " from PciRoot(...)
    ⋮BdsDxe: starting Boot0002 "UEFI QEMU QEMU HARDDISK " from PciRoot(...)

    # Use Incus client on local machine to forward VGA console output.
    incus console {REMOTE}:{INSTANCE} --type=vga
    ```

2. Fix network **interface** names. PCI slots may change during migration.

    ``` bash
    ip a
    ⋮ 2. enp5s0: ...
    vim /etc/network/interfaces
    ```

3. Install **incus-agent** for exec and metrics reporting.

    ``` bash
    mount -t 9p config /mnt  # Mounts from Incus host.
    cd /mnt
    ./install.sh
    ⋮ Incus agent has been installed reboot to confirm setup.

    reboot
    ```

4. Remove disk images used for import.

    ``` bash
    incus image list
    incus image delete {ALIAS OR HASH}  # Does not affect instance.
    ```

## Enable Serial Console
For VMs to attach to serial console instead of VGA console.

!!! abstract "/etc/default/grub"
    0644 root:root

    ``` toml
    # On instance.
    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash console=tty0 console=ttyS0,115200n8"
    ```

``` bash
# On instance.
update-grub
reboot
```

``` bash
# On Incus or client.
incus start {INSTANCE} --console
```

[a]: https://linuxcontainers.org/incus/docs/main/howto/migrate_from_lxc/#migrate-from-lxc
[b]: README.md#management-trusts-and-tokens
[c]: README.md#api-access
[d]: ../README.md#incus-client
