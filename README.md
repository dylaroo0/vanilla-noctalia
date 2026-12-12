# Vanilla OS 3 — Labwc + Noctalia v5

A lean, low-RAM Vanilla OS 3 image (`ghcr.io/vanilla-os/gnome:latest` base) where GNOME stays unloaded in RAM while you work in **Labwc + Noctalia v5**.

## What's Included

- **Desktop & Files:** Labwc Wayland compositor, Noctalia v5 shell, Thunar file manager (with archives & network GVfs), Foot terminal, Mousepad editor
- **Internet & Browser:** Firefox ESR, NetworkManager applet & connection editor
- **Displays:** `wdisplays` (drag-and-drop monitor arrangement), `kanshi` (auto-saved monitor profiles), `wlr-randr`
- **Controls & Portals:** `pavucontrol` (audio), `blueman` (Bluetooth), `nwg-look` + `qt6ct` (theming), `grim` + `slurp` + `wl-clipboard`, `xdg-desktop-portal-wlr` + `xdg-desktop-portal-gtk`
- **Drive Salvage:** `gddrescue`, `testdisk`, `ntfs-3g`, `exfatprogs`
- **App Stores & AppImages:** Flathub preconfigured (`/usr/share/flatpak/remotes.d`) plus `noctalia-starter-setup` for **Bazaar**, **Gear Lever** (`~/AppImages`), **Warehouse**, **Flatseal**, **Apx GUI**, and optional **Obsidian / Fabric / VS Code**

## Key Shortcuts

- **`Super + Space`** — Noctalia App Launcher
- **`Super + S`** — Noctalia Control Center
- **`Super + ,`** — Noctalia Settings
- **`Super + Enter`** — Terminal (`foot`)
- **`Super + B`** — Web Browser (`firefox-esr`)
- **`Super + E`** — File Manager (`thunar`)
- **`Super + D`** — Display Arrangement (`wdisplays`)
- **`Super + 1`..`4`** — Switch Material Rooms (`Super + Shift + 1`..`4` to move a window)

*(Right-click the desktop anytime for quick access to apps, displays, Disks, and Starter Setup.)*

## Install / Update on Vanilla OS 3

If you are **already on this image**, upgrade and reboot:

```bash
sudo abroot upgrade
```

If you are switching from another Vanilla OS 3 image, rebase and reboot:

```bash
sudo abroot rebase ghcr.io/dylaroo0/vanilla-noctalia:main
```

At login, pick **Labwc** from the session gear menu. Once logged in, run **Starter Setup (Stores & AppImages)** from the launcher or desktop right-click menu (or run `noctalia-starter-setup` in Foot).
