# Vanilla OS v3 — Labwc + Noctalia v5

Additive, low-RAM Vanilla OS v3 custom OCI image (`ghcr.io/vanilla-os/desktop:v3`) adding:
- **Labwc** (lightweight Wayland compositor with right-click desktop menu & starter Material Rooms)
- **Noctalia v5** (native Wayland shell)
- **Thunar** (XFCE file manager) + **Foot** (lightweight terminal)

Keeps every built-in Vanilla OS feature untouched while letting you log into **Labwc + Noctalia v5** at the GDM gear menu without loading GNOME into RAM.

## Switch a Vanilla OS v3 VM / Machine to This Image

```bash
sudo abroot rebase dylaroo0/vanilla-noctalia:main
```
