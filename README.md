<p align="center">
  <img src="assets/icon.png" width="112" alt="PhoneLink Pro logo" />
</p>

<h1 align="center">PhoneLink Pro</h1>

<p align="center">
  Link your Android phone to your Windows PC over Wi‑Fi or hotspot. No cable, no cloud, no account.<br />
  <a href="../../releases/latest"><b>Download the latest version</b></a>
</p>

<p align="center">
  <img src="assets/overview-dark.png" width="820" alt="PhoneLink Pro on Windows, showing a connected phone, its battery, Wi‑Fi, storage, music and recent files" />
</p>

## Download

Open **[Releases](../../releases/latest)** and download:

| File | For |
|---|---|
| `PhoneLink-Pro-Setup-x.y.z.exe` | Windows 10 and 11 (installer) |
| `PhoneLink-Pro-Portable-x.y.z.exe` | Windows, no install needed |
| `PhoneLink-Pro.apk` | Android 10 or newer |

## Features

**Files and clipboard**
- Send files and whole folders both ways, with live progress. Drag and drop onto the window, or right-click a file › **Send to › PhoneLink Pro**.
- Big files pause when Wi‑Fi drops and continue from where they stopped. Live speed and time left are shown.
- Shared clipboard for text and images. Login codes (OTP) from the phone go straight to the PC's clipboard.
- **Send to PC** and **Open on PC** in the phone's Share menu.

**Phone on your PC**
- Notifications on the PC, with reply, the app's own buttons, and per-app filters.
- Text messages (SMS): read, reply and start new chats.
- Calls: see who's calling, decline or reply with a text, browse call history and contacts, and call from the PC.
- Photos and the phone's storage, browsable from the PC.
- See and control the phone's screen with the mouse and keyboard, hear its sound, open its apps, and record it to a video.
- Use the phone's camera from the PC: live view, snapshots and full-quality photos.
- What's playing on the phone, with music controls.

**PC from your phone**
- Touchpad, keyboard and media remote. Lock the PC.
- Presentation clicker with an on-screen laser pointer; volume keys change slides.
- Wake the PC (Wake‑on‑LAN), make it beep to find it, see its battery and what's playing on it.

**Everyday**
- Find my phone (rings even on silent), battery and network at a glance, Do Not Disturb sync.
- Several phones on one PC. Quick Settings tiles and a home-screen widget.
- Light and dark themes that follow Windows and Android (Material You).
- Updates itself from this page (every download is checked against its SHA‑256), and App lock with fingerprint or PIN on the phone.

<p align="center">
  <img src="assets/notifications-light.png" width="49%" alt="Notifications page" />
  <img src="assets/transfers-light.png" width="49%" alt="Transfers page" />
</p>

### New in 1.19
- **4-digit PIN:** use a quick PIN instead of a password (Settings › Connection password › 4-digit PIN). The phone shows a number keypad. A password is still the safer choice on shared Wi‑Fi.

### New in 1.18
- **Storage space:** see how full your phone is and **what's using space**, folder by folder, largest first.
- **Search the whole phone** by file name, not just the open folder.
- **Edit on PC:** open a phone file (Word, Excel, a photo…) in its PC app; every time you save, the change goes back to the phone.
- **Keyboard:** Delete, F2 to rename, Ctrl+A, Ctrl+C to copy to the PC.

### New in 1.17
- **Manage phone files:** rename, delete and create folders from the PC (it always asks before deleting; you can turn this off on the phone). Copy a whole folder as one ZIP.
- **New on your phone:** Overview shows your latest camera photos, screenshots, downloads and WhatsApp files. Click one to preview it.
- **Security:** a one-click fix if Windows Firewall blocks your phone, one-time codes are no longer saved, and clipboard history is kept for 7 days.
- **Motion:** copied files fly to Transfers, and folders slide in as you open them.

### New in 1.16
- **Preview phone files before copying:** pictures, videos (frames and length), PDFs (first pages), text files, music (cover and details) and app installers. Step through files with the arrow keys; **Open** copies a file and opens it in its app.
- **Phone storage:** click a folder to open it, small pictures next to photos and videos, sort by name, date, size or type, a filter box, and hidden files tucked away.

### New in 1.15
- **Phone screen:** screenshots and screen recordings (MP4) are saved in Downloads › PhoneLink Pro, with a **Show in folder** link. Drop files on the phone screen window to send them.
- **Motion:** the tray icon glows when a phone connects or a file arrives, and the window opens with a smooth fade. Finished transfers show how long they took and the average speed.
- **Fixes:** notifications in the portable version, the tray menu no longer closes by itself, and a clear message if Windows can't read your saved password after an update.

### New in 1.14
- **Rebuilt in Rust:** the Windows app is now about 3 MB to download instead of about 100 MB, starts faster and uses less memory. Same screens and features.
- **No admin needed:** installs for your Windows user only, without a permission prompt.
- **Nothing to redo:** your password, settings and paired phones carry over, and the old version is removed automatically.

### New in 1.12
- **Search everything:** one box on the PC (Ctrl+K) finds phone messages, contacts, photos, files and notifications.
- **Motion:** liquid charging animation, shimmering placeholders while loading, numbers that roll to new values, and a live pulse on the phone while linked.

### New in 1.11
- **Folder sync:** new photos and videos in the phone folders you pick (Camera, Screenshots…) copy to the PC by themselves.
- **Copy files across:** copy files in File Explorer and paste them on the phone, or copy a file on the phone and paste it on the PC.
- **Full-screen touchpad** with three-finger gestures, plus more keyboard shortcuts.
- **PC power from the phone:** screen off, sleep, restart, shut down (with a 30-second warning you can cancel).

## Private and secure

- Everything stays on your own network. Nothing goes through the internet or a server.
- You set a connection password on the PC. A phone needs that password (plus your approval the first time) to connect.
- All traffic, files included, is encrypted end to end (AES‑256‑GCM with a key derived from your password).
- Screen sharing and screen control only start when you allow them on the phone, every time.
- Each message is numbered, so a recorded message can't be replayed. Web pages can't reach the link, and repeated wrong passwords pause new logins.
- On the phone, the PC key is locked in Android's Keystore and left out of cloud backups. Passwords copied from a password manager are never synced.
- Files received on the PC are marked as downloaded, so Windows warns before opening programs or macros from them.

## Set up

1. Install the app on the PC and on the phone.
2. On the PC, create a connection password.
3. On the phone, tap **Scan QR code**, scan the code on the PC and type the password.
4. Allow the phone on the PC. Done: it reconnects by itself from now on.

Both must be on the same Wi‑Fi, or the PC connected to the phone's hotspot.

**First time on Windows:** Windows SmartScreen may say "Windows protected your PC" because the app is new. Click **More info › Run anyway**.

**First time on Android:** allow installing from your browser or file manager when asked. For phone control, Android 13+ may also ask you to allow restricted settings: **Settings › Apps › PhoneLink Pro › ⋮ › Allow restricted settings**.

## Questions or problems

Open an [issue](../../issues) with your Windows version, your phone model and what happened.

---

© 2026 Abdul Basit Soomro. All rights reserved. The apps are free to download and use. The source code is not public. See [LICENSE](LICENSE).
