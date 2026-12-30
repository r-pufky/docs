# Troubleshooting

## Slow Transfers on NFS Backed Dir Mount
Incus dir mounts use rsync with compression by default.

``` bash
# Ensure cluster nodes are set to use fast mesh cluster network.
incus cluster show
⋮cluster.https_address: 10.11.11.20:844

# Disable rsync compression for any NFS dir backed storage.
incus storage set {POOl} rsync.compression false
```

## Storage Volume Not Found
Local dir driver requires individual creation and configuration on each node.

!!! danger ""
    ``` bash
    incus config set storage.backups_volume=incus-data/backups-hv1 --target=hv1
    ⋮Error: Failed validation of "storage.backups_volume": Failed loading storage volume "incus-data/backups-hv1" in "default" project: Storage volume not found
    ```

Add local dir driver maps for cluster.

``` bash
# list storage pool and confirm all locations are set. Note used_by does not
# map node hv1.
incus storage show incus-data
⋮config: {}
⋮description: ""
⋮name: incus-data
⋮driver: dir
⋮used_by:
⋮  - /1.0/storage-pools/incus-data/volumes/custom/backups-hv2?target=hv2
⋮  - /1.0/storage-pools/incus-data/volumes/custom/backups-hv3?target=hv3
⋮  - /1.0/storage-pools/incus-data/volumes/custom/images-hv2?target=hv2
⋮  - /1.0/storage-pools/incus-data/volumes/custom/images-hv3?target=hv3
⋮status: Created
⋮locations:
⋮  - hv3
⋮  - hv2
⋮  - hv1
```

``` bash
# Attempt to map incus-data/backups-hv1 on hv1
incus storage volume create incus-data backups-hv1 --target=hv1
⋮Error: Volume path "/var/lib/incus/storage-pools/incus-data/custom/default_backups-hv1" already exists

ls -la /var/lib/incus/storage-pools/incus-data/custom/default_backups-hv1

# If there are NO files.
rmdir /var/lib/incus/storage-pools/incus-data/custom/default_backups-hv1
incus storage volume create incus-data backups-hv1 --target=hv1
incus config set storage.backups_volume=incus-data/backups-hv1 --target=hv1

# If there are files.
mv /var/lib/incus/storage-pools/incus-data/custom/default_backups-hv1 /tmp/backups-hv1-old
incus storage volume create incus-data backups-hv1 --target=hv1
mv /tmp/backups-hv1-old/* /var/lib/incus/storage-pools/incus-data/custom/default_backups-hv1/
rmdir /tmp/backups-hv1-old
incus config set storage.backups_volume=incus-data/backups-hv1 --target=hv1

# Confirm map is now present.
incus storage show incus-data
⋮config: {}
⋮description: ""
⋮name: incus-data
⋮driver: dir
⋮used_by:
⋮  - /1.0/storage-pools/incus-data/volumes/custom/backups-hv1?target=hv1
⋮  - /1.0/storage-pools/incus-data/volumes/custom/backups-hv2?target=hv2
⋮  - /1.0/storage-pools/incus-data/volumes/custom/backups-hv3?target=hv3
⋮  - /1.0/storage-pools/incus-data/volumes/custom/images-hv2?target=hv2
⋮  - /1.0/storage-pools/incus-data/volumes/custom/images-hv3?target=hv3
⋮status: Created
⋮locations:
⋮  - hv3
⋮  - hv2
⋮  - hv1
```
