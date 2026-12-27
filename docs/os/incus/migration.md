# Migration
[Migrate instances from Proxmox][a].

!!! warning "Mount PVE backing read only"
    Migrations are much simplier and faster when PVE writes to a backing store
    and Incus is able to read those files directly from it.

    Alternatively use **SSH** and **rsync --sparse**.

## LXC

!!! warning "PVE OCI technology preview"
    Manual import (e.g. modifying rootfs) must be done for these containers to
    import correctly. Recommend just re-creating them.

    PVE munges many things inside the containers themselves to make them run as
    LXC containers. Incus automated import does not handle these cases.

### Manual

``` bash
# On PVE.
pct stop {CID}

# NFS mount points will automatically be excluded.
vzdump {CID} --dumpdir /tmp --compress zstd

# Date only needs to be changed if creation date is important for you.
date +%s
⋮ 1798086065
vim /tmp/metadata.yaml
⋮ architecture: "x86_64"
⋮ creation_date: 1798086065
⋮ properties:
⋮   os: "Debian"
⋮   release: "trixie"
⋮   description: "Migrated Proxmox CT"

tar -cvf /tmp/metadata.tar -C /tmp metadata.yaml
```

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

# Apply additional profiles (or re-order). First start may take a few minutes.
incus start {INSTANCE}
```

### Automatic
Streams rootfs over rsync to incus cluster and translates automatically. Setup
[incus-migrate with trust][b]. Detailed [instructions here][c].

``` bash
# On PVE.

# Mount container rootfs /var/lib/lxc/{CID}/rootfs.
pct mount {CID}

# Migration (interactive only).
incus-migrate
⋮Please provide Incus server URL: https://10.11.11.30:8443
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

pct umount {CID}
```

``` bash
# On incus.

# Apply additional profiles (or re-order). First start may take a few minutes.
incus start {INSTANCE}
```

## VMs

### Prepare VM
Proxmox VMs need to be cleaned up before importing.

!!! warning "Windows"
    Install VirtIO drivers and shutdown.

!!! warning "Linux"
    Configure UEFI VMs to use disk instead of NVRAM for UEFI boot.

    ``` bash
    grub-install --removable
    ⋮ Installing for x86_64-efi platform.
    ⋮ Installation finished. No error reported.

    shutdown -h now
    ```

### Manual

#### Prep VM Disk Format
Incus uses RAW disk format. Convert **ALL** existing disks to RAW.

``` bash
# On PVE.

# Raw disks on directory mounts require no processing.

# .qcow2
qemu-img convert -p -f qcow2 -O raw /var/lib/vz/images/{VID}/vm-{VID}-disk-0.qcow2 /tmp/vm.raw

# LVM-thin block device.
qemu-img convert -p -f raw -O raw /dev/pve/vm-{VID}-disk-0 /tmp/vm.raw

# ZFS block device.
qemu-img convert -p -f raw -O raw /dev/zvol/rpool/data/vm-{VID}-disk-0 /tmp/vm.raw
```

``` bash
# On Incus.

# Create a bare VM
incus init {INSTANCE} --empty --vm \
  -c limits.cpu=2 \
  -c limits.memory=4GiB \
  -d root,size=32GiB

# Disable secure boot if VM does not use it.
incus config set {INSTANCE} security.secureboot=false

# Disk: directory / NFS / BTRFS storage pool.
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

``` bash
incus-migrate
Please provide Incus server URL: https://10.11.11.30:8443
Certificate fingerprint: {FINGERPRINT}
ok (y/n)? y

1) Use a certificate token
2) Use an existing TLS authentication certificate
3) Generate a temporary TLS authentication certificate
Please pick an authentication mechanism above: 1
Please provide the certificate token: {TOKEN}

Remote server:
  Hostname: hv3
  Version: 7.8

What would you like to create?
1) Container
2) Virtual Machine
3) Virtual Machine (from .ova)
4) Custom Volume

Please enter the number of your choice: 2
Would you like to target a specific server or group in the cluster? [default=no]: no
Name of the new instance: steam
Please provide the path or URL to a disk, partition, or qcow2/raw/vmdk image file: /d/pve/images/107/vm-107-disk-2.raw
Does the VM support UEFI booting? [default=yes]: yes
Does the VM support UEFI Secure Boot? [default=yes]: no

Instance to be created:
  Name: steam
  Project: default
  Type: virtual-machine
  Source: /d/pve/images/107/vm-107-disk-2.raw
  Source format: raw
  Config:
    security.secureboot: "false"

Additional overrides can be applied at this stage:
1) Begin the migration with the above configuration
2) Override profile list
3) Set additional configuration options
4) Change instance storage pool or volume size
5) Change instance network
6) Add additional disk
7) Change additional disk storage pool

Please pick one of the options above [default=1]: 1
Instance steam successfully created
```

Run through [post-migration cleanup](#post-migration-cleanup) steps.

### Post-Migration Cleanup

1. Confirm boot OK and no disk errors (See [Incus Client][d] setup).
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

2. Fix network **interface** names. PCI slots may change between Proxmox and
   Incus.

    ``` bash
    ip a
    ⋮ 2. enp5s0: ...
    vim /etc/network/interfaces
    ```

3. Install incus-agent for 'incus exec' and metrics reporting.

    ``` bash
    mount -t 9p config /mnt  # Mounts from Incus host.
    cd /mnt
    ./install.sh

    ⋮ Incus agent has been installed reboot to confirm setup.
    reboot
    ```

4. Once confirmed, remove disk images used for import.
    These can safely be removed after import.

    ``` bash
    incus image list
    incus image delete {ALIAS OR FINGERPRINT}
    ```

## Enable Serial Console
For VMs to attach to serial console instead of VGA console

``` bash
incus start steam --console

# Enable serial console in GRUB.
sudo sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT="\([^"]*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 console=tty0 console=ttyS0,115200n8"/' /etc/default/grub

update-grub
```

[a]: https://linuxcontainers.org/incus/docs/main/howto/migrate_from_lxc/#migrate-from-lxc
[b]: cluster_management.md#management-trusts-and-tokens
[c]: http://localhost:8000/r-pufky/docs/os/incus/migration
[d]: README.md#incus-client
