# mango-center-strip

A tiling layout for [MangoWM](https://github.com/mangowm/mango) built around a **centered main area** and a **top strip** for auxiliary windows — designed with large monitors in mind.

The name describes what you see at each window count:

- **1 window:** a single centered frame (**70% width × 75% height**).
- **2 windows:** a vertically centered pair sharing **70% of the screen height** (**50/50** by default).
- **3+ windows:** the main pair anchors the lower **70%**, with remaining windows arranged in the **top strip** above them.

- **Layout name:** `center_strip` (for `layout_name:` rules and `setlayout`)
- **Layout symbol:** `CS` (shown in bars / `mmsg` output)
- **Reset dispatcher:** `reset_center_strip`

## Screenshots

<p align="center">
  <img src="examples/1_window.png" width="550" alt="center_strip with 1 window centered at 70% width and 75% height"><br>
  <em>1 window — centered frame (70% × 75%)</em>
</p>

<p align="center">
  <img src="examples/2_windows.png" width="550" alt="center_strip with 2 windows arranged as a vertically centered pair"><br>
  <em>2 windows — vertically centered pair</em>
</p>

<p align="center">
  <img src="examples/multiple_windows.png" width="550" alt="center_strip with multiple windows showing the main pair below and auxiliary windows in the top strip"><br>
  <em>Multiple windows — main pair with top strip</em>
</p>

## Features

- **Centered 1-window mode:** a lone window is presented as a generous centered frame (70% × 75%) rather than stretched fullscreen.
- **Per-tag state:** ratios and top-strip weights are remembered separately for each tag and monitor.
- **Keyboard resizing:** `resizewin` adjusts ratios in fixed `0.05` steps in the pressed direction (any non-zero offset applies one step; ratios are clamped to sensible bounds so windows never collapse).
  - With 1 window: adjusts single-window width/height.
  - With 2+ windows: vertical resize adjusts the main area height; horizontal resize adjusts the main split, the 3rd window's top-strip width, or the focused top-strip window's weight (when 4+ windows).
- **1:1 pointer drag resizing:** `moveresize` with `curresize` (e.g. `SUPER` + right-click) is anchored at grab start and tracks the cursor 1:1.
  - With 4+ windows in the top strip, dragging a divider moves **only that divider** between the two adjacent windows — their combined width is preserved and other windows do not shift.
- **Instant reset:** `reset_center_strip` restores all default ratios and weights on the current tag.

## Compatibility

Tested and build-verified against:

- MangoWM **0.19.23** (tag `0.19.23`, commit `7386c59c`)
- MangoWM `main` at commit `c2dfcc45` (post-0.19.23)
- wlroots **0.20.x** (built against 0.20.3)

## Installation

Clone MangoWM and apply the patch on top of a release tag or `main` (the patch is a plain diff, so apply it with `git apply` or `patch` rather than `git am`):

```sh
git clone https://github.com/mangowm/mango.git
cd mango

# Apply without committing
git apply /path/to/mango-center-strip/patches/0001-layout-add-center-strip-layout.patch
# or: patch -p1 < /path/to/mango-center-strip/patches/0001-layout-add-center-strip-layout.patch

# Optional: stage and commit it yourself (with your own author/message)
# git apply --index /path/to/mango-center-strip/patches/0001-layout-add-center-strip-layout.patch
# git commit -m "layout: add center_strip layout"
```

Build and install (see MangoWM's documentation for distribution-specific build dependencies):

```sh
meson setup build --prefix=/usr/local/
ninja -C build
sudo ninja -C build install
```

Log out and back into your MangoWM session (or restart MangoWM) to load the new binary.

## Configuration

Add the following to your `~/.config/mango/config.conf` (see [`examples/center_strip.conf`](examples/center_strip.conf) for a ready-to-copy snippet):

```ini
# Use center_strip on all tags and monitors:
tag_rule=id:*,layout_name:center_strip

# Example: only on an external monitor, keep tile on the laptop panel:
# tag_rule=id:*,monitor_name:eDP-1,layout_name:tile
# tag_rule=id:*,monitor_name:DP-3,layout_name:center_strip

# Switch to center_strip manually
bind=SUPER,t,setlayout,center_strip

# Keyboard ratio resizing (fixed 0.05 ratio step in the pressed direction)
bind=SUPER+ALT,Left,resizewin,-50,+0
bind=SUPER+ALT,Right,resizewin,+50,+0
bind=SUPER+ALT,Up,resizewin,+0,-50
bind=SUPER+ALT,Down,resizewin,+0,+50

# Reset all ratios and top-strip weights on the current tag
bind=SUPER+ALT,0,reset_center_strip,

# 1:1 cursor-anchored pointer drag resize
mousebind=SUPER,btn_right,moveresize,curresize
```

Notes:

- `center_strip` applies one `0.05` ratio step for any non-zero `offsetx`/`offsety` in `resizewin`; the `±50` values above match MangoWM's conventional resize binds and work well alongside other layouts.
- `switch_layout` (next/previous layout cycling) and `mmsg` report the layout as `center_strip` (symbol `CS`).

