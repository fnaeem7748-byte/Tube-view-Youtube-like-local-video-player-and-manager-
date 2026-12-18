# Tube-view-Youtube-like-local-video-player-and-manager-

**TubeView Offline** is a native, offline-first, YouTube-style Android video player and local media manager
---

## Key Features

### YouTube-Style Home Feed & Search
- **Clean Video Feed:** Edge-to-edge 16:9 cards with crisp **1280px HD thumbnails** (luminance-checked scene extraction + disk caching), resolution badges (`HD`, `2K`, `4K`), duration tags, watch progress bars, and color-coded folder avatars.
- **Smart Filter Chips:** `All`, `Recently added`, `Continue watching`, `Short clips`, `Long videos`, `HD & 4K`, `Unwatched`, plus top device folders.
- **Native Search Experience:** Full-width search header with search history and folder/title suggestions.
- **Themes & Motion:** Light, Dark, and Auto (System) theme modes with shimmer skeleton loading screens and smooth layout animations.

### Native Watch Page & Universal Player (LibVLC)
- **Scroll-to-Shrink Video Stage (`WatchScrollView`):** Scrolling down in the portrait watch feed smoothly shrinks the video vertically to free up browsing space for **Up Next**, and expands back when scrolling to the top.
- **Persistent Floating Miniplayer:** Swipe down on the player (or tap minimize) to dock into a draggable, corner-snapping floating miniplayer with edge-tucking, swipe-up expand, bottom-drag dismiss, and **Picture-in-Picture (PiP)** support.
- **Smart Fullscreen:** Supports landscape fullscreen for widescreen videos and portrait `9:16` fullscreen for vertical videos, with display-cutout handling.
- **Touch Gestures:**
  - Double-tap left/right for `±10s` skip (stackable)
  - Long-press for `2x` playback speed
  - Vertical swipe on left/right edges for **Brightness** & **Volume** HUD
  - Horizontal swipe or seekbar drag with live thumbnail scrubbing preview
  - Pinch-to-zoom & pan in fullscreen
- **Player Settings Sheet:** Playback speed (`0.25x`–`2.0x`), Loop, Sleep Timer, Aspect Ratio (`Fit`, `Zoom to fill`, `Stretch`, `16:9`, `4:3`, `Original`), Hardware/Software decoder switch, Ambient mode glow, Audio track & Subtitles/CC selection, Stable volume, and Screen lock.
- **Watch Actions:** Folder channel bar (tap to open folder), `Move`, `Rename`, `Share`, `Delete`, expandable description sheet, and `Up Next` queue with `Autoplay` + queue filters.

### Shorts Vertical Reels
- Full-screen vertical snap-scrolling reels player for short clips.
- Quick side rail actions: **Select / Multi-select**, **Sound Mute/Unmute**, **Rename**, **Move**, **Delete**, and **Expand** to full player.

### Folders & Device Storage File Manager
- **Dual Browse Modes:** Switch between **Folders** (List or 2-column Grid) and **Device Storage** directory explorer with breadcrumbs and folder **Play All** queue.
- **Sorting & Hidden Files:** Sort by `Count`, `Size`, `Name`, or `Newest`, plus an optional toggle in Library to include hidden `.dot` / `.nomedia` folders.
- **Batch File Operations:** Long-press to multi-select videos and batch **Move** (with destination folder picker + `+ Folder` creation) or batch **Delete** with live progress overlays.

### Library, History & 30-Day Recycle Bin
- **Watch Activity:** Tracks total watch time, watched count, `Continue watching` shelf, and watch history.
- **30-Day Recycle Bin:** Deleted videos are moved to `.recycle_bin` for 30 days before automatic purge. Supports **Restore** (automatically recreating deleted original folders), **Restore All**, **Delete Permanently**, and **Empty Bin**.
- **Media Tools:** Open any file via system picker, play direct network/stream URLs (`http`, `https`, `rtsp`), manage storage permissions, and rescan device media.

---

## Supported Formats & Codecs

- **Containers:** `MKV`, `MP4`, `MOV`, `AVI`, `FLV`, `F4V`, `WebM`, `TS`, `M2TS`, `MTS`, `VOB`, `WMV`, `ASF`, `RMVB`, `RM`, `DivX`, `Xvid`, `3GP`, `3G2`, `MPG`, `MPEG`, `OGV`, `OGG`, `M4V`, `MXF`, `M3U8`, `MPD`, and more.
- **Video Codecs:** `H.265 / HEVC` (8-bit & 10-bit), `H.264 / AVC`, `AV1`, `FFV1`, `VP9`, `VP8`, `MPEG-1/2/4`, `VC-1`, `Xvid` (including raw `.264` / `.265` / `.hevc` / `.av1` / `.ffv1` streams).
- **Audio & Subtitles:** `AAC`, `AC3`, `E-AC3`, `DTS`, `TrueHD`, `FLAC`, `Opus`, `Vorbis`, `MP3`, `SRT`, `ASS`, `SSA`, `PGS`.

---
