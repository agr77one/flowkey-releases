# Flowkey Preview releases

Installers for **Flowkey Preview**, Flowkey with its new Windows shell, and the update feed its
installed copies read. There is no source code here: each release is published by Flowkey's release
build.

## Install

Open the [latest release](https://github.com/agr77one/flowkey-releases/releases/latest), download
`Flowkey-Preview-Setup-<version>.exe` and double-click it. It installs for your Windows account only
(no admin) and doesn't replace Flowkey if you already have it: both use the same settings, notes and
recordings.

## Updates

Once installed, Flowkey Preview updates itself. It checks a few minutes after it starts and then once
a day, and the tray's **Check for updates** checks right away. It asks before installing, never
during a recording, and starts again when it's done.

Each release has:

- `Flowkey-Preview-Setup-<version>.exe`: the installer
- `Flowkey-Preview-Setup-<version>.exe.sig`: its signature. Flowkey installs an update only if this
  signature matches the key built into it.
- `latest.json`: the feed, naming the newest version and its installer
