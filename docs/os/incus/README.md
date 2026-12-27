# [Incus][a]
Incus is a next-generation system container, application container, and virtual
machine manager with [strong documentation][d].

It provides a user experience similar to that of a public cloud. With it, you
can easily mix and match both containers and virtual machines, sharing the same
underlying storage and network.

!!! tip "Incus refers to VMs, system containers, and app containers as **instances**"

### Incus Client
Incus client is a stand-alone binary that may be used for instance connections
and remote cluster management. Only API access is needed. See [API Access][c]
for cluster API setup.

Download [incus binary][d] or install from package manager. Mis-matched client
and server versions will work with a potentially restricted feature set.

``` bash
# Enroll client.
incus remote add {REMOTE}  # will prompt for token.
incus remote add {REMOTE} {TOKEN}

# Switch remotes.
incus remove switch {NAME}

# Show remotes.
incus list

# Forward VGA console output to local machine.
incus console {REMOTE}:{INSTANCE} --type=vga
```

[a]: https://linuxcontainers.org/incus
[d]: https://linuxcontainers.org/incus/docs/main/
[c]: cluster_management.md#api-access
[d]: https://github.com/lxc/incus/releases/download/v7.8.0/bin.linux.incus.x86_64
