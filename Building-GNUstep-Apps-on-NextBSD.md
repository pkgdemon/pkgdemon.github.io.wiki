# Building GNUstep apps on NextBSD

This guide sets up a complete desktop as a normal user: the apps, the NextBSD theme, and a session with no window manager. GNUstep apps draw their own title bars, and WindowManager is installed for plain X11 programs but only runs when you open it. Root isn't needed.

| Repository | What it provides |
|---|---|
| [nextbsd/nextbsd-theme](https://github.com/nextbsd/nextbsd-theme) | The NextBSD dark theme, its icons and fonts |
| [nextbsd/apps-terminal](https://github.com/nextbsd/apps-terminal) | Terminal, with colors the theme can set |
| [nextbsd/apps-workspace](https://github.com/nextbsd/apps-workspace) | Workspace (`Workspace.app`, formerly FileViewer) and its File Viewer windows |
| [nextbsd/apps-dock](https://github.com/nextbsd/apps-dock) | The Dock (`DockWM.app`) |
| [nextbsd/apps-innerspace](https://github.com/nextbsd/apps-innerspace) | InnerSpace, a live desktop background |
| [nextbsd/apps-xlibre](https://github.com/nextbsd/apps-xlibre) | WindowManager, title bars for plain X11 programs. Installed, but only runs when you open it. |

## Requirements

Complete [Building GNUstep core libraries on NextBSD](Building-GNUstep--Core-Libraries-on-NextBSD) first.

### `~/.zprofile`

```sh
source /System/Library/Makefiles/GNUstep.sh
export LIBRARY_PATH=/usr/X11/lib:/Developer/Link
export CPATH=/usr/X11/include
export GNUSTEP_INSTALLATION_DOMAIN="USER"
```

Log in again after creating it.

### `~/.xinitrc`

```sh
. /System/Library/Makefiles/GNUstep.sh

pkill -u "$USER" -x gpbs
/System/Library/Tools/gpbs --daemon &
sleep 1

openapp DockWM.app &
DOCK_PID=$!
sleep 1

openapp Workspace.app

kill $DOCK_PID
pkill -u "$USER" -x gpbs
```

Workspace runs in the foreground, so quitting it ends the session.

The `gpbs` lines start a fresh pasteboard server for each session and stop it at the end. A `gpbs` left over from an earlier X session is still registered but attached to a display that's gone. Every app then waits 30 seconds on it before starting a new one, which shows as a black screen after `startx`. If you already have a `.xinitrc`, add these lines to it.

## Install

Clone everything:

```sh
cd ~
git clone git@github.com:nextbsd/nextbsd-theme.git
git clone https://github.com/nextbsd/apps-terminal.git
git clone https://github.com/nextbsd/apps-workspace.git
git clone https://github.com/nextbsd/apps-dock.git
git clone https://github.com/nextbsd/apps-innerspace.git
git clone https://github.com/nextbsd/apps-xlibre.git
```

Build and install them:

```sh
for repo in nextbsd-theme apps-terminal apps-workspace apps-dock apps-innerspace apps-xlibre; do
  (cd ~/$repo && gmake install)
done
```

Everything installs under your home folder: apps in `~/Applications`, the theme in `~/Library/Themes`, and its fonts in `~/Library/Fonts`.

Turn on the theme, have GNUstep draw its own title bars, and leave app icons to the Dock:

```sh
defaults write NSGlobalDomain GSTheme NextBSD
defaults write NSGlobalDomain GSBackHandlesWindowDecorations NO
defaults write NSGlobalDomain GSSuppressAppIcon YES
```

With `GSSuppressAppIcon`, apps show no app icon of their own and the Dock shows them, as on NeXTSTEP. Minimized windows still go to the bottom of the screen.

Start the desktop:

```sh
startx
```

In the Dock's settings, turn on the common tile option so the Dock uses the theme's dark tile.

To go back to the default look, run `defaults write NSGlobalDomain GSTheme GNUstep` and reopen your apps.

## InnerSpace

Open `InnerSpace.app` from Workspace or the Dock. It runs as a live background behind your other windows. Its **Run** menu item starts the full-screen saver.

InnerSpace also loads modules from `~/Library/InnerSpace`, not `~/Library/Bundles`.

## WindowManager for plain X11 programs

WindowManager is installed with the other apps, but nothing starts it. You only need it for programs that aren't GNUstep apps, such as `xterm`. It leaves GNUstep windows and the Dock alone, and only adds title bars to other X11 programs. Compositing is off by default.

Start it when you need it by double-clicking `WindowManager.app` in Workspace, or with `openapp WindowManager.app`. Leave it out of `.xinitrc`. To stop it:

```sh
pkill -x WindowManager
```

## Known limitations

- Workspace copies and recursively deletes folders through `/proc/self/fd/...`, and NextBSD has no `/proc`. Expect those two operations to fail.
- Translucency needs a compositor that honors window opacity, so it isn't available in this setup.
- Theme icons are normal resolution, and may look soft at 2× display scaling.
