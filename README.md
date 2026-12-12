# Vanilla OS 3 — Umbriel & Labwc + Noctalia v5

A lean, low-RAM Vanilla OS 3 image (`ghcr.io/vanilla-os/gnome:latest` base) where GNOME stays unloaded in RAM while you work in **Umbriel + Noctalia v5** or **Labwc + Noctalia v5**.

## What's Included

- **Desktop & Files:** Umbriel & Labwc Wayland compositors, Noctalia v5 shell, **Luciole** & **Thunar** file managers (with archives & network GVfs), Foot terminal, Mousepad editor
- **Internet & Browser:** Firefox ESR, NetworkManager applet & connection editor
- **Displays:** Umbriel native per-output display management, `wdisplays` (drag-and-drop monitor arrangement), `kanshi` (auto-saved monitor profiles), `wlr-randr`
- **Controls & Portals:** `pavucontrol` (audio), `blueman` (Bluetooth), `nwg-look` + `qt6ct` (theming), `grim` + `slurp` + `wl-clipboard`, `xdg-desktop-portal-umbriel`, `xdg-desktop-portal-wlr`, `xdg-desktop-portal-gtk`
- **Drive Salvage:** `gddrescue`, `testdisk`, `ntfs-3g`, `exfatprogs`
- **App Stores & AppImages:** Flathub preconfigured (`/usr/share/flatpak/remotes.d`) plus `noctalia-starter-setup` for **Bazaar**, **Gear Lever** (`~/AppImages`), **Warehouse**, **Flatseal**, **Apx GUI**, and optional **Obsidian / Fabric / VS Code**
- **Easy Config Editing:** Run **Edit Umbriel Config** or **Edit Labwc Right-Click Menu** from the launcher or Labwc right-click menu

## Key Shortcuts

- **`Super` (tap)** or **`Super + Space`** — Noctalia App Launcher
- **`Super + S`** — Noctalia Control Center
- **`Super + ,`** — Noctalia Settings
- **`Super + Enter`** — Terminal (`foot`)
- **`Super + B`** — Web Browser (`firefox-esr`)
- **`Super + E`** / **`Super + Shift + E`** — File Managers (`thunar` / `luciole`)
- **`Super + D`** — Display Arrangement (`wdisplays`)
- **`Super + O`** *(Umbriel)* — Workspace Overview (`Super + Shift + O` for Window Spread)
- **`Super + Alt + L`** *(Umbriel)* — Cycle room layout (`stacking` / `scrolling` / `dwindle` / `master`)
- **`Super + /`** *(Umbriel)* — Interactive Shortcut Cheatsheet
- **`Super + 1`..`4`** — Switch Material Rooms (`Super + Shift + 1`..`4` to move a window)

*(In Labwc, right-click the desktop anytime for quick access to apps, displays, Disks, Starter Setup, and **Customize Desktop**.)*

## Install / Update on Vanilla OS 3

If you are **already on this image**, upgrade and reboot:

```bash
pkexec abroot upgrade
```

If you are switching from another Vanilla OS 3 image, rebase and reboot:

```bash
pkexec abroot rebase ghcr.io/dylaroo0/vanilla-noctalia:main
```

At login, click the gear icon to pick **Umbriel** or **Labwc**. Once logged in, run **Starter Setup (Stores & AppImages)** from the launcher (or `noctalia-starter-setup` in Foot).
