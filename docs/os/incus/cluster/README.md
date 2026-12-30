# Cluster Management
Configure all nodes homogeneously.

!!! success "Incus Rewards Planning"
    Incus generally requires more front-end setup work but simplifies ongoing
    use and lifecycle management.

    Create the cluster first. Then map out and create storage locations before
    adding instances to cluster.

## API Access
Tools and cluster management uses REST API. No SSH is required. Local node
management uses sockets.

### Generate Enrollment Token
Enrollment Tokens are one-time use and used to generate TLS certificates. TLS
certificates are retained until expiry or removed from the trust store.

``` bash
# Expose API and generate enrollment token.
incus config set core.https_address=10.8.8.10:8443  # Node API IP.
incus config set core.remote_token_expiry=1H  # Token must be used in 1 hour.
incus config trust add proxmox-migration  # Single use token.

# TLS trust list can be shown and expired.
incus config trust list
incus config trust remove {HASH}
```

See [Incus client configuration][a].

### Management Trusts and Tokens

``` bash
# Show current trusts.
incus config trust list
incus config trust list-tokens

# Remove trust.
incus config trust remove {HASH}
incus config trust remove-token {TOKEN}
```

## [Add Container Repositories][b]

``` bash
# github container repository.
incus remote add ghcr https://ghcr.io --protocol=oci

incus remote list
```

## Image Updates
Any image updates may automatically be checked and updated.

``` bash
incus config set images.auto_update_cached true  # Update cached images.
incus config set images.auto_update_interval 24  # Every 24 hours.

# Manually update images.
incus image refresh {ALIAS OR HASH}
```

## Instance Resource Usage

``` bash
# Show detailed snapshot
incus info plex

# Show CPU, Memory, Disk Use
incus top --refresh 10
```

## Instance Node Management
**incus init** and **incus launch** ignore which node you run the command from
and automatically schedule new instances on whichever cluster member currently
has the fewest instances.

### Control Instance Placement
``` bash
# Specify the node at creation.
incus init {IMAGE} {NAME} --target {NODE}

# Move an existing container to preferred node.
incus stop maintainerr
incus move maintainerr --target {NODE}
incus start maintainerr

# Prevent a node from receiving automatic placements.
incus cluster set hv3 scheduler.instance=manual
```

### Move to new node

``` bash
incus config show {NAME} --expanded

# This is a bind mount.
⋮postgres_backup:
⋮  path: /srv/backup/postgres
⋮  source: /d/archive/backup/srv/postgres
⋮  type: disk

# This is a CUSTOM mount (e.g. block device).
⋮data:
⋮  pool: default
⋮  source: mox-data
⋮  type: disk

incus stop {NAME}

# Bind mounts do NOT need to be moved. Only CUSTOM mounts do. RootFS is always
# migrated with move.
incus storage volume move default/mox-data default/mox-data \
  --target hv2 \
  --destination-target hv1

# Incus clients use pull/push instead of relay through client.
incus move {NAME} --target=hv1 --mode=pull

incus move {NAME} --target=hv1


incus start {NAME}
```

[b]: https://linuxcontainers.org/incus/docs/main/reference/image_servers
