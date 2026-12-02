# Troubleshooting

## [Plex Repository Breaks Updates][l]
Plex signing keys were recently changed multiple times to get to a modern
signing key. This may leave Plex packaging in a broken state and prevent APT
updates due to bad keys.

``` bash
# Execute fix script from Plex to resolve.
curl -LsSf https://repo.plex.tv/scripts/setupRepo.sh | sudo bash
```

## Fixing Playback Issues

### Playback freezes when scrubbing (seeking)
Original streaming protocol does not handle scrubbing (seeking) well. Use
[alternative protocol][m] for clients.

!!! example "Plex Settings ➔ Debug"
    * Use alternate streaming protocol for video playback: ✔

### Crash During Library Scanning
Deep media analysis and scrubbing image generation will cause the plex service
to stall and crash during library scans.

1. Disable [GenerateBIFBehavior](config.md#generatebifbehavior). Scrubbing image
   generation are generated every 2 seconds for the entire length of each
   video. Not required for use.
2. Increase [GenerateBIFFrameInterval](config.md#generatebifframeinterval). If
   scrubbing must be kept on set the interval to the player scrub time
   (typically 10-15 seconds) which will exponentially reduce system load.
3. Use scheduled intervals with notifications from download clients. [Network
   mounted filesystems][d] cannot use iNotify for Plex library scans.
   Enable [ScheduledLibraryUpdatesEnabled](config.md#scheduledlibraryupdatesenabled),
   disable [FSEventLibraryUpdatesEnabled](config.md#fseventlibraryupdatesenabled),
   [FSEventLibraryPartialScanEnabled](config.md#fseventlibrarypartialscanenabled).

!!! tip "Keep DB cache at default (40MB)"
    Increasing the cache size [does not resolve library][e] freezes during
    updates or preview generation. It only increases the likelyhood of data
    loss during a Plex crash.

### Playback Fails / App Crashes
Generally this happens when you are playing media on Plex Home Theater or Plex
app, where **transcoding** is being used. The app will crash generally with a
message:

!!! danger ""
    Conversation failed. Transcoder crashed or failed to start up

This usually happens because the transcoder was not able to write to the
transcoding directory.

1. Ensure **Transcoding** directory is setup properly on Plex Server.
2. Ensure **/tmp/Transcode** is owned by the right user. Changing the running
   user without re-creating this directory will cause this to happen.

### Playback, transcoding, and Plex are Slow
Many Plex issues are from [long-running databases][c] that need pruning.

``` bash
wget -O /tmp/DBRepair.sh https://github.com/ChuckPa/PlexDBRepair/releases/latest/download/DBRepair.sh

# By default the script requires root which may interfere with squashed NFS
# mounts. Set no root user required only if needed.
sed -i 's/RootRequired=1/RootRequired=0/' /tmp/DBRepair.sh

chmod +x /tmp/DBRepair.sh

# Shutdown plex and copy database files (if needed). Always make backups.
systemctl stop plexmediaserver
cp /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plug-in\ Support/Databases/* /root/

# Set paging size to filesystem blocksize for optimum performance.
export DBREPAIR_PAGESIZE=4096
/tmp/DBRepair.sh --sqlite /usr/lib/plexmediaserver/Plex\ SQLite --databases /root

# Use automatic repair, then deflate databases
auto  # Check, repair, optimize, set paging size, vacuum, re-index.
deflate  # Clean orphaned data (statistics data).
exit
```

### [Spinning playback icon, no playback][a]
Generally if transcoding is setup right, then this is related to the **audio
transcoding** failing. Turn on debug logging on the server and look for:

!!! danger ""
    EAE timeout! EAE not running, or wrong folder? Could not read

This means you need to remap the **/tmp** directory to your transcoding
directory, as plex updated transcoding and split out audio and video encoding
into separate locations. Video transcodes in **/transcode** while audio
transcodes in **/tmp**. Mapping **/tmp** to the transcoding directory fixes
this.


## Managing Duplicates

### Duplicate Files for Single Files
This happens when two refreshes for a new file happen at the same time.
Generally this occurs because inotify detection is turned on in Plex, and
Sonarr is set to push a manual **update library** command to plex on
completion. Only **one** of these things should be enabled at once.

1. Move duplicate file out of Plex library.
2. Wait for episode refresh trigger / trigger manually (episode should be
   removed).
3. Move duplicate file into Plex library.
4. Wait for episode refresh trigger / trigger manually (episode should be
   removed). Dupe should be removed.


### Finding Duplicates
To show all detected duplicates in plex:

!!!tip "Plex ➔ TV Shows ➔ {TV Shows Dropdown in main window} ➔ Episodes"

!!!tip "Plex ➔ TV Shows ➔ {All in main window} ➔ Duplicates"

From there you can Inspect all shows.


## Optimizations

### [PlexCleaner][i]
Re-encode existing media to focus on direct-play. Useful to attempt to preserve
media quality while focusing on reducing server load and playback issues.

### [Maintainerr][j]
Maintain Plex server by automatically pruning unwatched and watched media as
well as Overseerr requests [Janitorr][k] is a command line only inspired
version.

### [Plex Generate Previews][f]
Offload thumbnail generation to parallel GPU threads on a schedule outside of
Plex butler updates. Reduces Plex load and allows for custom BIF intervals.

1. Disable [GenerateBIFBehavior](config.md#generatebifbehavior).
2. Configure service.

[imgc][g] may be used to further compress existing (and newly generated) images
to reduce Plex [metadata directory size][h].

## Legacy Plex Fixes
Fixes for early Plex servers. These generally do not appear anymore.

### [Backup State Configuration][b]
``` bash
cd /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plugin\ Support/Databases
echo ".dump metadata_item_settings" | sudo sqlite3 com.plexapp.plugins.library.db | grep -v TABLE | grep -v INDEX > viewstate-information-settings.sql
cd /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server
sudo cp -av Media /tmp/media-backup
sudo cp -av Metadata /tmp/metadata-backup
```

### Restoring Plex State Configuration
``` bash
cd /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plugin\ Support/Databases
cat viewstate-information-settings.sql | sudo sqlite3 com.plexapp.plugins.library.db
cd /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server
sudo cp -av /tmp/media-backup Media
sudo cp -av /tmp/metadata-backup Metadata
```

### Plex Stuck at Initial Startup
``` bash
# Stop Plex and remove Service Bundle Framework.
sudo service plexmediaserver stop
sudo ps -ef | grep -i plex
sudo kill -9 {REMAINING PIDS}
cd /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plugins
rm -f Service.bundle Framwork.bundle
sudo service plexmediaserver start
sudo reboot
```

[a]: https://forums.plex.tv/t/transcoder-fails-when-transcode-is-on-a-network-share/186681
[b]: https://plexapp.zendesk.com/hc/en-us/articles/201154527-Move-Viewstate-Ratings-from-One-Install-to-Another
[c]: https://github.com/ChuckPa/PlexDBRepair
[d]: https://community.synology.com/enu/forum/17/post/115743
[e]: https://forums.plex.tv/t/library-scan-causing-playback-issues/931608/12
[f]: https://github.com/stevezau/plex_generate_vid_previews
[g]: https://github.com/cvele/imgc
[h]: https://old.reddit.com/r/PleX/comments/1nk5p6u/small_tool_to_shrink_plex_and_other_image_caches/
[i]: https://github.com/ptr727/PlexCleaner
[j]: https://github.com/Maintainerr/Maintainerr
[k]: https://github.com/Schaka/janitorr
[l]: https://support.plex.tv/articles/235974187-enable-repository-updating-for-supported-linux-server-distributions
[m]: https://old.reddit.com/r/PleX/comments/lxns0n/why_does_seek_suck/gpo9nj4
