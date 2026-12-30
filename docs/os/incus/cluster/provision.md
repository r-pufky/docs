# Provision
Complete [base install][a].

## Initial Node

Interactive Setup
``` bash
incus admin init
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
```

Preseed Setup
``` bash
incus admin init --preseed < preseed.yaml  # Import existing configuration.
```

``` bash
incus admin init --dump  # Display the preseed configuration.
incus cluster list  # Shows all connected nodes.
```

## Add Node

``` bash
# On existing cluster node.
incus cluster add {NAME}
⋮Member {NAME} join token: {TOKEN}
```

``` bash
# On Joining Node expose API IP (not cluster network).
incus config set core.https_address=10.8.8.20:8443
```

Add [local storage][b] pools **before** adding cluster node. This will ensure
that **locations** for cluster pools are updated on join.

``` bash
# Quick reference from storage.
incus storage create default dir source=/d/incus/pools/hv2
incus storage create default dir
incus storage create incus-data dir source=/d/incus/data/hv2
incus storage volume create incus-data backups-hv2
incus storage volume create incus-data images-hv2
incus config set storage.backups_volume=incus-data/backups-hv2
incus config set storage.images_volume=incus-data/images-hv2

# Confirm local dir storage NFS mounts have been created.
incus storage show default
⋮config:
⋮  source: /d/incus/pools/hv2
⋮description: ""
⋮name: default
⋮driver: dir
⋮used_by: []
⋮status: Created
⋮locations:
⋮  - none  # Not in cluster, no location.

incus storage show incus-data
⋮config:
⋮  source: /d/incus/data/hv2
⋮description: ""
⋮name: incus-data
⋮driver: dir
⋮used_by:
⋮  - /1.0/storage-pools/incus-data/volumes/custom/backups-hv2
⋮  - /1.0/storage-pools/incus-data/volumes/custom/images-hv2
⋮status: Created
⋮locations:
⋮  - none  # Not in cluster, no location.
```

!!! abstract "/tmp/preseed.yaml"
    0640 root:root

    ``` yaml
    # Preseed cluster join without local storage mounts.
    cluster:
     enabled: true
     server_name: hv2
     server_address: 10.11.11.20:8443
     cluster_token: "{TOKEN}"
    ```

Join node to cluster and ensure cluster, API addresses are set.
``` bash
incus admin init --preseed < /tmp/preseed.yaml
incus cluster list

incus config set cluster.https_address=10.11.11.20:8443
incus config set core.https_address=10.8.8.20:8443
```

## Reset Node

!!! danger "Data destructive."

``` bash
systemctl stop incus.service incus.socket
rm -rf /var/lib/incus  # All state and storage pools will be deleted.
systemctl start incus.service incus.socket

# Ready to re-configure or re-join.
incus admin init
```

[a]: install.md
[b]: storage.md
