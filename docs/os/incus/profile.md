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

* A **default** profile is automatically attached to new instances unless
  specified otherwise. Typically this sets a default network adapter and
  storage pool. See [Default Cluster Profile][b].
* Profiles are **linked**. Changes automatically propagate to instances using
  the profile.
* Any setting configured directly on the instance overrides defined Profiles.
* Profile name is a **string**. Dotted notation can be used to organize
  profiles. Create a scheme that works for you.

     Pre/Postfix | Purpose
    -------------|---------
              d. | Disk settings.
              n. | Network settings.
              s. | Storage settings.
              c. | Container settings.
              a. | App container settings.
           vlan. | VLAN settings.
          idmap. | IDmap settings.
           boot. | Boot settings.
           .rw   | Read/write permission.
           .ro   | Readonly permission.

``` bash
# Profiles can be directly imported with YAML.
incus profile create {NAME}
incus profile edit {NAME} < name.yml

# Export profile to YAML.
incus profile show {NAME} > name.yml

for profile in $(incus profile list --format csv -c n); do
  incus profile show "${profile}" > "${profile}.yml"
done

# Directly edited (Descriptions can only be edited here).
incus profile edit {NAME}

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

# Apply VLAN after instance configuration.
incus profile assign music default  # Reset to default.
incus profile add music c.c4m4nt  # Add profiles in desired order.
```

## Profile Templates

### Container Defaults

``` bash
# Description: cpu=4 memory=4GiB nesting=true
incus profile create c.c4m4nt
incus profile set container.default limits.cpu=4
incus profile set container.default limits.memory=4GiB
incus profile set container.default security.nesting=true
```

### Bootstrapping (cloud-init)
Cloud init is supported and can be used to setup instances for further
management by ansible automatically.

``` yaml
incus profile create ansible

# Set root login with public key only and install SSH, sudo, python3.
incus profile edit ansible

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
incus profile remove {INSTANCE} ansible

# Or removed after configured.
incus exec {INSTANCE} -- touch /etc/cloud/cloud-init.disabled
```

### NIC

``` bash
# Define the ethernet interface. Apply VLAN profiles afterwards.
incus profile create a.music
incus profile device set a.music eth0 type nic
incus profile device set a.music eth0 nictype bridged
incus profile device set a.music eth0 parent vmbr0
incus profile device set a.music eth0 hwaddr 10:66:6a:f5:a4:2b
```

### VLANS

``` bash
# Note: set static MAC address using NIC.
incus profile create vlan.5
incus profile device add vlan.5 eth0 nic \
  nictype=bridged \
  parent=vmbr0 \
  vlan=5
```

### UID/GID Mapping

``` yaml
incus profile create idmap.media

# raw.idmap may block on restricted Incus projects unless UID/GID is within
# the range specified in restricted.idmap.uid, restricted.idmap.gid.
#
# Maps media user/group to host.
incus profile edit idmap.media

config:
raw.idmap: |
    uid 5555 5555
    gid 5555 5555
```

### GPU Passthrough
See [Mapping UID/GID](#uidgid-mapping) for mapping container UID/GID to host
system.

``` bash
# Confirm GPU is visible in Incus using kernel drivers.
incus info --resources --target {NODE} | grep -i gpu
⋮ GPU:
⋮   Driver: amdgpu (7.3.4+deb13-amd64)
⋮     Driver: amdgpu

# Confirm correct GPU kernel drivers: amdgpu or nvidia.
lspci -nnk | grep -EA3 'VGA|Display|3D'
⋮ 01:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Granite Ridge [Radeon Graphics] [1002:13c0] (rev d8)
⋮ 	Subsystem: Device [1f4c:b021]
⋮ 	Kernel driver in use: amdgpu
⋮ 	Kernel modules: amdgpu

# Check device permissions (needed for mapping).
ls -la /dev/dri/
stat -c '%n %u:%g %a' /dev/dri/renderD* /dev/dri/card* 2>/dev/null
⋮ crw-rw----  1 root video  226,   0 Dec 22 01:40 card0  # Display.
⋮ crw-rw----  1 root render 226, 128 Dec 22 01:40 renderD128  # Rendering.
⋮ /dev/dri/renderD128 0:992 660  # Debian group render (992).
⋮ /dev/dri/card0 0:44 660  # Debian group video (44).

# Set the GID used for the GPU device in the instance.
incus profile create gpu
RENDER_GID=$(stat -c '%g' /dev/dri/renderD128)
echo "Host render GID: ${RENDER_GID}"
incus profile device add gpu gpu0 gpu gid="${RENDER_GID}"

# NVIDIA cards only (passes kernel drivers directly to container).
incus profile set gpu nvidia.runtime=true
incus profile set gpu linux.kernel_modules=nvidia,nvidia_uvm

# GPU can be attached to container or attached when created.
incus launch images:debian/13 {INSTANCE} \
  --target hv1 \
  --profile default \
  --profile media \
  --profile gpu
incus profile add {INSTANCE} gpu
incus restart {INSTANCE}

# Confirm GPU render node and permissions are correct.
incus exec {INSTANCE} -- ls -ln /dev/dri/renderD128
⋮ crw-rw----+ 1 0 992 226, 128 Dec 23 23:28 /dev/dri/renderD128
```

### Disks
Host disk mounts are pass-through only: Incus leaves your user data untouched
when removed.

  Proxmox                      | Incus                               | Purpose
 ------------------------------|-------------------------------------|---------
  ro=1                         | readonly=true                       | Mount readonly.
  shared=1                     | propagation=rslave                  | Propagate mount changes to instance.
  mountoptions=discard,noatime | raw.mount.options="discard,noatime" | Block storage options.
  mountoptions=discard,noatime | raw.mount.options="noatime"         | Dir storage options (passthrough to underlying filesystem, discard always removed).

!!! warning "NFS dir mounts"
    Never use **propagation** or **raw.mount.options**. These are controlled by
    NFS exports.

``` bash
# Shared read-only media mounts.
incus profile create d.media.ro
# First: profile, Second: device name.
incus profile device add d.media.ro d.media.ro disk \
  source=/d/art \
  path=/d/media \
  readonly=true

# Multiple mounts can be specified in a profile.
incus profile create a.plex
incus profile device add a.plex plex_app disk \
  source=/d/srv/plex/app \
  path=/srv/plex
incus profile device add a.plex plex_backup disk \
  source=/d/archive/backup/srv/plex \
  path=/srv/backup/plex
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

[a]: https://linuxcontainers.org/incus/docs/main/profiles
[b]: cluster_management.md#default-cluster-profile
