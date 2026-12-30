# [Profile][a]

!!! success "Profiles are a key concept"
    Do a majority of instance configuration through profiles. Always set a
    description.

An Incus profile is a reusable configuration template used to apply a set of
settings and hardware devices to multiple containers or virtual machines at
once.

## Key Concepts
[Profiles are applied][a] in specified order from (CLI left to right)
overriding an options that were set in previous profiles.

!!! warning "Device profiles are overwritten, not merged"

* A **default** profile is automatically attached to new instances unless
  specified otherwise. Typically this sets a default network adapter and
  storage pool. See [Default Cluster Profile][b].
* Profiles are **linked**. Changes automatically propagate to instances using
  the profile.
* Any setting configured directly on the instance overrides defined Profiles.
* Profile name is a **string**. Dotted notation can be used to organize
  profiles. Create a scheme that works for you.

``` bash
# Profiles can be directly imported with YAML.
incus profile create {NAME}
incus profile edit {NAME} < name.yml

# Export profile to YAML.
incus profile show {NAME} > name.yml

for profile in $(incus profile list --format csv -c n); do
  incus profile show "${profile}" > "${profile}.yml"
done

# Descriptions are a profile property.
incus profile set {PROFILE} --property description="Your new description here"

# Created explicitly on the command line.
incus profile create {NAME}
incus profile device add {NAME} vlan.5 eth0 nic nictype=bridged parent=vmbr0 vlan=5

# Attach/remove profile to an instance.
incus profile add {INSTANCE} {PROFILE}
incus profile remove {INSTANCE} {PROFILE}

# Show all defined profiles.
incus profile list
incus profile show {NAME}
```

## Reorder Profiles
Profiles may be re-ordered after creation to ensure correct application.

``` bash
# Show current application order.
incus config show music | sed -n '/^profiles:/,/^devices:/p'
incus config show music --expanded

# Apply VLAN after instance configuration.
incus profile assign music default  # Reset to default.
incus profile add music c.c4m4nt  # Add profiles in desired order.
```

## Default Profile
Define default options for any instances that do not explicitly set options.

``` bash
# Default instances will have bridged eth0 network with root disk on default
# (NFS) disk store.

# Default cluster interface to use.
incus profile device set default eth0 nictype=bridged parent=vmbr0 vlan=5

# Default cluster storage to use.
incus profile device add default root disk path=/ pool=default

# Update description.
incus profile default --property descriptiong="eth0=vmbr0 bridged vlan=5 /=default"
```

## Resource Defaults

``` bash
incus profile create c.c4m4nt
incus profile set c.c4m4nt --property description="LXC: cpu=4 memory=4GiB nesting=true"
incus profile set c.c4m4nt limits.cpu=4
incus profile set c.c4m4nt limits.memory=4GiB
incus profile set c.c4m4nt security.nesting=true
```

## Bootstrapping (cloud-init)
Cloud init is supported and can be used to setup instances for further
management by ansible automatically.

``` yaml
incus profile create init.ansible

# Set root login with public key only and install SSH, sudo, python3.
incus profile edit init.ansible

config:
  cloud-init.user-data: |
    package_update: true
    packages:
      - openssh-server
      - sudo
      - python3

    disable_root: false
    ssh_pwauth: false

    users:
      - name: root
        ssh_authorized_keys:
          - {SSH PUBLIC KEY}

    runcmd:
      - systemctl enable --now ssh

# After bootstrapping the profile can be removed.
incus profile remove {INSTANCE} init.ansible

# Or removed after configured.
incus exec {INSTANCE} -- touch /etc/cloud/cloud-init.disabled
```

## NIC
Add to instance specific profile.

``` bash
incus profile create music
incus profile device add music eth0 nic \  # eth0 internal interface name.
  nictype=bridged \
  parent=vmbr0 \
  vlan=5 \
  hwaddr=10:66:6a:f5:a4:2b
  ipv4.address=10.5.5.5/24  # OCI container only.
  ipv4.gateway=10.5.5.1  # OCI container only.
  # external interface name: random(default), mac (MAC address), custom.
  # Useful for additional routing / rules externally.
  host_name=music
```

## UID/GID Mapping

``` yaml
incus profile create idmap.media

# raw.idmap may block on restricted Incus projects unless UID/GID is within
# the range specified in restricted.idmap.uid, restricted.idmap.gid.
#
# Maps media user/group to host.
incus profile edit idmap.media

# Alternatively 'both 5555 5555' will set both UID/GID.
config:
raw.idmap: |
    uid 5555 5555
    gid 5555 5555
```

## GPU Passthrough
See [Mapping UID/GID](#uidgid-mapping) for mapping container UID/GID to host
system.

``` bash
# Confirm GPU is visible in Incus using kernel drivers.
incus info --resources --target {NODE} | grep -i gpu
⋮GPU:
⋮  Driver: amdgpu (7.3.4+deb13-amd64)
⋮    Driver: amdgpu

# Confirm correct GPU kernel drivers: amdgpu or nvidia.
lspci -nnk | grep -EA3 'VGA|Display|3D'
⋮01:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Granite Ridge [Radeon Graphics] [1002:13c0] (rev d8)
⋮	Subsystem: Device [1f4c:b021]
⋮ Kernel driver in use: amdgpu
⋮	Kernel modules: amdgpu

# Check device permissions (needed for mapping).
ls -la /dev/dri/
stat -c '%n %u:%g %a' /dev/dri/renderD* /dev/dri/card* 2>/dev/null
⋮crw-rw----  1 root video  226,   0 Dec 22 01:40 card0  # Display.
⋮crw-rw----  1 root render 226, 128 Dec 22 01:40 renderD128  # Rendering.
⋮/dev/dri/renderD128 0:992 660  # Debian group render (992).
⋮/dev/dri/card0 0:44 660  # Debian group video (44).

# Set the GID used for the GPU device in the instance.
incus profile create hw.gpu
RENDER_GID=$(stat -c '%g' /dev/dri/renderD128)
echo "Host render GID: ${RENDER_GID}"
incus profile device add hw.gpu gpu0 gpu gid="${RENDER_GID}"

# NVIDIA cards only (passes kernel drivers directly to container).
incus profile set hw.gpu nvidia.runtime=true
incus profile set hw.gpu linux.kernel_modules=nvidia,nvidia_uvm

# GPU can be attached to container or attached when created.
incus launch images:debian/13 {INSTANCE} \
  --target hv1 \
  --profile default \
  --profile media \
  --profile gpu
incus profile add {INSTANCE} hw.gpu
incus restart {INSTANCE}

# Confirm GPU render node and permissions are correct.
incus exec {INSTANCE} -- ls -ln /dev/dri/renderD128
⋮crw-rw----+ 1 0 992 226, 128 Dec 23 23:28 /dev/dri/renderD128
```

## Audio Passthrough

``` bash
# Sounds devices should be 0660.
ls -l /dev/snd/*
⋮crw-rw---- 1 root audio 116,  7 Dec 27 00:37 /dev/snd/controlC0
⋮crw-rw---- 1 root audio 116, 11 Dec 27 00:37 /dev/snd/controlC1
⋮crw-rw---- 1 root audio 116,  6 Dec 27 00:37 /dev/snd/hwC0D0
⋮crw-rw---- 1 root audio 116, 10 Dec 27 00:37 /dev/snd/hwC1D0
⋮crw-rw---- 1 root audio 116,  2 Dec 27 00:37 /dev/snd/pcmC0D3p
⋮crw-rw---- 1 root audio 116,  3 Dec 27 00:37 /dev/snd/pcmC0D7p
⋮crw-rw---- 1 root audio 116,  4 Dec 27 00:37 /dev/snd/pcmC0D8p
⋮crw-rw---- 1 root audio 116,  5 Dec 27 00:37 /dev/snd/pcmC0D9p
⋮crw-rw---- 1 root audio 116,  9 Dec 27 00:37 /dev/snd/pcmC1D0c
⋮crw-rw---- 1 root audio 116,  8 Dec 27 00:37 /dev/snd/pcmC1D0p
⋮crw-rw---- 1 root audio 116,  1 Dec 27 00:37 /dev/snd/seq
⋮crw-rw---- 1 root audio 116, 33 Dec 27 00:37 /dev/snd/timer
⋮
⋮/dev/snd/by-path:
⋮total 0
⋮lrwxrwxrwx 1 root root 12 Dec 27 00:37 pci-0000:01:00.1 -> ../controlC0
⋮lrwxrwxrwx 1 root root 12 Dec 27 00:37 pci-0000:01:00.6 -> ../controlC1

# Create audio device and map audio group (GID: 29).
# Add instance user to audio group: usermod -aG audio {USER}
incus profile create hw.audio

# Mixer/control interface.
incus profile device add hw.audio snd-controlC1 unix-char path=/dev/snd/controlC1 uid=0 gid=29
# PCM capture.
incus profile device add hw.audio snd-pcmC1D0c unix-char path=/dev/snd/pcmC1D0c uid=0 gid=29
# PCM playback.
incus profile device add hw.audio snd-pcmC1D0p unix-char path=/dev/snd/pcmC1D0p uid=0 gid=29
# ALSA sequencer.
incus profile device add hw.audio snd-seq unix-char path=/dev/snd/seq uid=0 gid=29
# ALSA timer.
incus profile device add hw.audio snd-timer unix-char path=/dev/snd/timer uid=0 gid=29
```

## Disks
Host disk mounts are pass-through only: Incus leaves your user data untouched
when removed.

!!! warning "NFS dir mounts"
    Never use **propagation** or **raw.mount.options**. These are controlled by
    NFS exports. See
    [Proxmox Options Translations](#proxmox-option-translations).

``` bash
# Shared read-only media mounts.
incus profile create d.media.ro

# First: profile, Second: device name.
incus profile device add d.media.ro d.media.ro disk \
  source=/d/art \
  path=/d/media \
  readonly=true

# Multiple mounts can be specified in a profile.
incus profile create plex
incus profile device add plex plex_app disk \
  source=/d/srv/plex/app \
  path=/srv/plex
incus profile device add plex plex_backup disk \
  source=/d/archive/backup/srv/plex \
  path=/srv/backup/plex
```

## OCI Environment Variables
Set in the config section.

``` bash
incus profile create maintainerr
incus profile set maintainerr environment.TELEMETRY "off"
incus profile set maintainerr environment.TZ "America/Los_Angeles"
incus profile set maintainerr user.tags "arr"
```

## Autostart

``` bash
incus profile create boot.auto
incus profile set boot.auto boot.autostart=true
```

## Startup Delay

``` bash
incus profile create boot.delay.5
incus profile set boot.auto boot.autostart.delay=5
```

## Startup Priority

``` bash
incus profile create boot.priority.10
incus profile set boot.auto boot.autostart.priority=10
```

## User Tags
de-facto custom key used for filtering instances.

``` bash
incus profile set {INSTANCE} user.tags="game,gpu,core"

# Instances can now be filtered easily.
incus list user.tags="production"
incus list user.tags="(game|db)"  # Return game or db.
```

## Proxmox Option Translations
Instance [configuration options][c].

  Proxmox                                   | Incus                               | Purpose
 -------------------------------------------|-------------------------------------|---------
  cores: 8, sockets: 1                      | limits.cpu=8                        | Maps directly to 8 vCPUs.
  memory: 16384, balloon: 2048              | limits.memory: 16GiB                | Incus enables memory ballooning on VMs by default.
  bios: ovmf, pre-enrolled-keys=1           | security.secureboot=true            | Incus VMs use OVMF (UEFI) and Secure Boot by defaultt. efidisk0 is managed automatically.
  machine: q35, scsihw: virtio-scsi-single  | N/A                                 | Incus VMs always use QEMU q35 and virtio-scsi with discard enabled.
  net0: ...,bridge=vmbr0,tag=5              | nictype=bridged parent=vmbr0 vlan=5 | Attaches eth0 to vmbr0 tagged on VLAN 5.
  scsi0: pve:107/vm-107-disk-2.raw,size=32G | N/A                                 | Maps to the primary root block device.
  startup: order=3500                       | boot.autostart.priority=3500        | Sets boot ordering.
  startup: up=5                             | boot.autostart.delay=5              | Sets startup delay.
  ro=1                                      | readonly=true                       | Mount readonly.
  shared=1                                  | propagation=rslave                  | Propagate mount changes to instance.
  mountoptions=discard,noatime              | raw.mount.options="discard,noatime" | Block storage options.
  mountoptions=discard,noatime              | raw.mount.options="noatime"         | Dir storage options (passthrough to underlying filesystem, discard always removed).
  unprivileged: 1                           | security.privileged=false           | Default is False.
  N/A                                       | shift=true                          | Automatically map Host➔Container UID/GID.

[a]: https://linuxcontainers.org/incus/docs/main/profiles
[b]: cluster_management.md#default-cluster-profile
[c]: https://linuxcontainers.org/incus/docs/main/explanation/instance_config
