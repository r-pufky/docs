# Migration
[Migrate instances from Proxmox][a].

## LXC Containers

!!! tip "After migration convert imported container settings to profiles"
    Create an **a.{NAME}** profile containing instance specific settings. Set
    base [NIC Configuration](profile.md#nic) and apply a VLAN profile.

### Manual

``` bash
# On PVE.
pct stop {CID}

# NFS mount points will automaticlaly be excluded.
vzdump {CID} --dumpdir /tmp --compress zstd
scp /tmp/vzdump-lxc-{CID}-*.tar.zst incus.example.com:/tmp

# A majority of containers will use the same metadata.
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
scp /tmp/metadata.tar incus.example.com:/tmp
```

#### Recommend script and using NFS mount instead of SCP to Incus machine.
!!! abstract "incus-migrate"
    0755 root:root

    ``` bash
    #!/usr/bin/env bash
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
incus image import /tmp/metadata.tar /tmp/vzdump-lxc-{CID}-*.tar.zst --alias imported-{CID}
incus init imported-{CID} {INSTANCE} \
  --profile default \
  --profile c.c4m4nt \
  --profile a.music \
  --profile vlan.5 \
  --profile d.cache.rw \
  --profile idmap.media \
  --profile boot.auto \
  --profile boot.delay.5 \
  --profile boot.priority.10 \
  ...

# Show current application order.
incus config show {INSTANCE} | sed -n '/^profiles:/,/^devices:/p'

# Confirm that a.{NAME} profile is applied, and VLAN is applied on top.
incus config show {INSTANCE} --expanded | grep -A 8 'eth0:'

# Apply any additionaly profiles then start.
# First start may take a few minutes.
incus start {INSTANCE}
```


### Automatic
Streams rootfs over rsync to incus cluster and translates automatically.
Complex setups may require manual migration.

!!! bug "TODO: move to cluster management and use for incus-client setup"

``` bash
# On Incus.

# Expose API and generate enrollment token.
# Enrollment Tokens are one-time use and used to generate a TLS certificate
# trust that can be revoked later.
incus config set core.https_address :8443
incus config set core.remote_token_expiry 1h
incus config trust add proxmox-migration
```

``` bash
# On PVE.

# Install incus-migrate.
go install github.com/lxc/incus/cmd/lxc-to-incus@latest

# Mount container rootfs /var/lib/lxc/{CID}/rootfs.
pct mount {CID}

incus-migrate
⋮ Local or remote target: no
⋮   https://incus.example.com:8443
⋮ Trust token: {TOKEN}
⋮ Type: container
⋮ Instance name: {CID}
⋮ Additional mounts: no  # Recommend minimal imports and manually adding later.
⋮ Overrides: any

pct umount {CID}
```

``` bash
# On incus.

# Remove TLS trust after migrations are complete.
incus config trust list-tokens
incus config trust revoke-token proxmox-migration

# Apply any profiles (including mounts, nesting, instance specific settings),
# then start. First start will take a few seconds.
incus start imported-{CID}
```

[a]: https://linuxcontainers.org/incus/docs/main/howto/migrate_from_lxc/#migrate-from-lxc
