# [imapsync][a]
Sync gmail to local imap server.

!!! danger "Email is considered abandoned after 180 days"
    [Electronic Communications Privacy Act (ECPA)][f] considers email stored on
    remote systems [abandoned][e] and legally discoverable without a
    **warrant** after 180 days.

    Highly recommended removing email from mail systems you do not personally
    control a few days before this limit.

## Setup
``` bash
git clone https://github.com/imapsync/imapsync /opt/imapsync

# Dependency / Pre-requisite list.
# ./INSTALL.d/prerequisities_imapsync

# Perl dependencies
apt install libio-tee-perl \
   libmail-imapclient-perl \
   libterm-readkey-perl \
   libunicode-string-perl \
   libcrypt-openssl-rsa-perl \
   libdata-uniqid-perl \
   libjson-perl \
   liblwp-online-perl \
   libreadonly-perl \
   libfile-copy-recursive-perl \
   libio-socket-inet6-perl \
   libsys-meminfo-perl \
   libregexp-common-perl \
   libfile-tail-perl \
   libauthen-ntlm-perl \
   libcgi-pm-perl \
   libclass-load-perl \
   libcrypt-ssleay-perl \
   libdigest-hmac-perl \
   libdist-checkconflicts-perl \
   libencode-imaputf7-perl \
   libio-compress-perl \
   libio-socket-ssl-perl \
   libmodule-scandeps-perl \
   libnet-dbus-perl \
   libnet-ssleay-perl \
   libpar-packer-perl \
   libtest-fatal-perl \
   libtest-mock-guard-perl \
   libtest-mockobject-perl \
   libtest-pod-perl \
   libtest-requires-perl \
   libtest-simple-perl \
   liburi-perl \
   libtest-nowarnings-perl \
   libtest-deep-perl \
   libtest-warn-perl \
   libjson-webtoken-perl \
   cpanminus \
   make

chmod -R root:root /opt/imapsync
/opt/imapsync/imapsync  # should display help if installed correctly.
```

### Create password files.
``` bash
# Create a security imapsync config directory.
mkdir -p ~/.config/imapsync && chmod 0700 ~/.config/imapsync
vim .config/imapsync/{gmail,mox}

# Set gmail Application password and lockdown file.
# https://myaccount.google.com/apppasswords
chmod 0400 ~/.config/imapsync/gmail

# Set personal mail server password and lock file.
chmod 0400 ~/.config/imapsync/mox
```

## Test Sync
Test sync with [gmail][d]. Ensure that both accounts connect and can enumerate
data.

``` bash
# Copy email older than 175 days to Archive folder.
# Source mail will only be deleted and expunged on successful copy.
# Limit daily transfers to 2.5GB (Gmail download limit).
# Existing email/folders on destination will not be deleted or overwritten.
/opt/imapsync/imapsync \
  --dry \
  --host1 imap.gmail.com --port1 993 --user1 {USER}@gmail.com \
    --passfile1 ~/.config/imapsync/gmail --ssl1 \
    --delete1 --expunge1 --exitwhenover 2500000000 \
  --host2 {YOUR IMAP SERVER} --port2 993 --user2 {USER}@example.com \
    --passfile2 ~/.config/imapsync/mox --ssl2 \
  --subfolder2 Archive --minage 175
```

## Install Service

!!! tip "Manually run first sync to confirm it works."

``` bash
mkdir -p ~/.config/systemd/user
```

!!! abstract "~/.config/systemd/user/imapsync.service"
    0644 {USER}:{USER}

    ``` toml
    [Unit]
    Description=Gmail to IMAP Sync Service
    After=network.target

    [Service]
    Type=oneshot
    # Use full paths.
    # Redirect logs with --log /home/{USER}/imapsync.log.
    ExecStart=/opt/imapsync/imapsync \
              --dry \
              --nolog \
              --host1 imap.gmail.com --port1 993 --user1 {USER}@gmail.com \
                --passfile1 /home/{USER}/.config/imapsync/gmail --ssl1 \
                --delete1 --expunge1 --exitwhenover 2500000000 \
              --host2 {YOUR IMAP SERVER} --port2 993 --user2 {USER}@example.com \
                --passfile2 /home/media/.config/imapsync/mox --ssl2 \
                --subfolder2 Archive --minage 175
    ```

!!! abstract "~/.config/systemd/user/imapsync.timer"
    0644 {USER}:{USER}

    ``` toml
    [Unit]
    Description=Daily Gmail to IMAP Sync Timer

    [Timer]
    OnCalendar=*-*-* 03:00:00
    Persistent=true

    [Install]
    WantedBy=timers.target
    ```

``` bash
# Enable user gmail sync.
systemctl --user daemon-reload
systemctl --user enable --now imapsync.timer
```

## Reference[^1][^2]
[^1]: https://askubuntu.com/questions/539102/error-install-imapsync
[^2]: https://blog.christosoft.de/2015/03/maildir-remove-duplicates

[a]: https://github.com/imapsync/imapsync
[b]: https://imapsync.lamiral.info/INSTALL.d/INSTALL.ArchLinux.txt
[c]: https://imapsync.lamiral.info/INSTALL.d/INSTALL.Debian.txt
[d]: https://imapsync.lamiral.info/FAQ.d/FAQ.Gmail.txt
[e]: https://www.newamerica.org/insights/our-vanishing-rights-time-to-update-outdated-email-privacy-law/
[f]: https://www.law.cornell.edu/uscode/text/18/part-I/chapter-119