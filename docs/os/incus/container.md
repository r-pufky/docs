# Container

# Plex raw LXC conversion
``` bash
incus launch images:debian/13 xplex \
    --target hv3 \
    --profile default \
    --profile plex \
    --profile gpu \
    --profile idmap.media \
    --profile m.art_media.ro \
    --profile m.music_final.ro \
    -c boot.autostart=true \
    -c boot.autostart.priority=2100 \
    -d root,size=15GiB \
    -d eth0,ipv4.address=10.5.5.225,hwaddr=02:06:52:51:03:CF
```
