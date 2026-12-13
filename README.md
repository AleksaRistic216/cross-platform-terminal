# Cross Platform Terminal (CPT)

A keyboard-driven terminal workspace for Linux, Windows, FreeBSD and NetBSD. Organize multiple terminal sessions and file browsers into tabbed views with flexible docking layouts — all without touching the mouse.

## Installation

### Arch Linux

CPT has its own pacman repository, so it installs and updates like any other package. Once:

```sh
# Trust the key CPT's packages are signed with. Check that the fingerprint
# pacman-key prints matches the one in the second command.
curl -fsSL https://github.com/AleksaRistic216/cross-platform-terminal/releases/download/arch/cpt.pub \
  | sudo pacman-key --add -
sudo pacman-key --lsign-key 097948F7F7065532449F78B8040DD05F08AF8813

# Add the repository to the end of /etc/pacman.conf
printf '\n[cpt]\nServer = https://github.com/AleksaRistic216/cross-platform-terminal/releases/download/arch\n' \
  | sudo tee -a /etc/pacman.conf

# Install it: -Syu, not -Sy, since a sync without the upgrade is a partial upgrade
sudo pacman -Syu cpt-bin    # or: yay -Syu cpt-bin / paru -Syu cpt-bin
```

This puts `cpt` in `/usr/bin` with a desktop entry and icon. From then on `sudo pacman -Syu` (or yay,
paru) keeps it up to date with the rest of your system. `cpt-bin` comes from this repository, not the
AUR; yay and paru install it from here like any repository package. The repository follows the
stable channel only.

The tar.gz and AppImage below work on Arch too.

### Linux

1. Download the latest `cpt-<version>-linux-x86_64.tar.gz` (or `.AppImage`) from the [Releases](../../releases) page.
2. **tar.gz** — extract and run:
   ```sh
   tar -xzf cpt-<version>-linux-x86_64.tar.gz
   ./cpt
   ```
   **AppImage** — make executable and run directly:
   ```sh
   chmod +x cpt-<version>-linux-x86_64.AppImage
   ./cpt-<version>-linux-x86_64.AppImage
   ```

No installation required. The binary is self-contained.

**Configuration** is stored in `~/.config/cpt/`.

### Windows

1. Download `cpt-<version>-windows-x86_64.zip` from the [Releases](../../releases) page.
2. Extract the zip.
3. Run `cpt.exe`.

**Configuration** is stored in `%APPDATA%\cpt\`.

### FreeBSD and NetBSD

1. Download `cpt-<version>-freebsd-x86_64.tar.gz` or `cpt-<version>-netbsd-x86_64.tar.gz` from the [Releases](../../releases) page.
2. Unpack it into `~/.local/bin`, which is where the in-app uninstaller looks for it:
   ```sh
   mkdir -p ~/.local/bin
   tar -xzf cpt-<version>-freebsd-x86_64.tar.gz -C ~/.local/bin
   ~/.local/bin/cpt
   ```

Both are x86_64 (amd64) builds and need a running X11 desktop.

- **FreeBSD 14.x.** FreeBSD 13 is end-of-life and not supported. The binary needs Mesa and the
  X11 client libraries from packages, which an X desktop already has:
  `pkg install mesa-libs mesa-dri libX11 libXext libXrandr libXcursor libXi libXfixes libXScrnSaver`.
- **NetBSD 10.x**, with the base system's X11 sets installed (`xbase` at least). They provide the
  X11 libraries and Mesa's `libGL.so.3`, which is what the binary uses; pkgsrc's MesaLib is not
  needed. Installing pkgsrc's `dbus` package is optional but recommended: without it, deleting the
  configuration directory makes the licence see this machine as a new one.

In-app updating (below) needs `curl`, which neither base system includes: `pkg install curl`
or `pkgin install curl`.

**Configuration** is stored in `~/.config/cpt/`.

## Features

- **Views** — tabbed workspaces, each with an independent docking layout
- **Terminals** — full PTY terminals with tabs, splits, and zoom
- **File Browser** — lightweight panel for navigating the filesystem
- **Workflows** — named sequences of steps (prepend text, run scripts) that inject into a terminal (off by default; turn on in Settings)
- **Keyboard shortcuts** — fully rebindable; all defaults listed in [docs/keyboard-shortcuts.md](docs/keyboard-shortcuts.md)

## Documentation

| Guide | Description |
|-------|-------------|
| [Getting Started](docs/getting-started.md) | First launch, core concepts, basic workflow |
| [Keyboard Shortcuts](docs/keyboard-shortcuts.md) | Full reference of all default key bindings |
| [Customization](docs/customization.md) | Rebinding shortcuts, config file locations |

## Updating

Open **CPT logo → About** and click **Check for Update**. If a newer version is available, click **Download & Install** — the app will replace itself in place and prompt you to restart.

No manual download or installer needed. The update runs in the background and does not interrupt your session.

An install from the pacman repository (`cpt-bin`) is pacman's to update, not the app's: the About
window still tells you a new version is out, but points you at `sudo pacman -Syu` instead of
offering to install it.

### Unstable builds

Under **CPT logo → About** you can tick **Offer unstable pre-release builds** to be offered pre-release versions as they are cut, ahead of the stable release. They carry the newest features and the newest bugs, so expect rough edges — an update offer says plainly when it is an unstable build, before you install it.

You are still offered a stable release whenever it is the newer one, so unticking the box leaves you on the next stable version rather than stranding you on a pre-release.

## Uninstalling

Open **CPT logo → About** and click **Uninstall...**. The dialog lists exactly what will be
removed and offers a **Keep my settings and stay signed in** option. Confirming closes the app and
removes the installation.

To uninstall without opening the app, run `uninstall.sh` from the AppImage bundle:

```sh
./uninstall.sh                 # remove everything, including settings
./uninstall.sh --keep-config   # keep settings and stay signed in
```

On Arch, remove the package with `sudo pacman -R cpt-bin` (and the `[cpt]` section from
`/etc/pacman.conf`). The in-app uninstaller only
removes your settings there, and says so.

Or remove the files by hand:

| Platform | Installed files | Configuration |
|----------|-----------------|---------------|
| Arch Linux (`cpt-bin`) | `/usr/bin/cpt`, `/usr/share/applications/cpt.desktop`, `/usr/share/icons/hicolor/256x256/apps/cpt.png` (all pacman's: `pacman -R cpt-bin`) | `~/.config/cpt/` |
| Linux | `~/.local/bin/cpt`, `~/.local/share/applications/cpt.desktop`, `~/.local/share/icons/hicolor/256x256/apps/cpt.png` | `~/.config/cpt/` |
| FreeBSD, NetBSD | `~/.local/bin/cpt` (plus the desktop entry and icon, if `install.sh` put them there) | `~/.config/cpt/` |
| Windows | `%LOCALAPPDATA%\CPT\`, Start Menu shortcut `Cross Platform Terminal.lnk` | `%APPDATA%\cpt\` |

Deleting the configuration directory signs the license out on that machine and resets the machine
id — keep it if you plan to reinstall.

## Reporting Issues

Bug reports and feature requests go to the [Issues](../../issues) page. Please include:
- Cross Platform Terminal (CPT) version (shown in the title bar or **CPT logo → About**)
- What you did, what you expected, what happened
- Any relevant terminal output
