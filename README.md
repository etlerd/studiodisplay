# studiodisplay
A simple in-studio display for showing videos, images, sounds and web pages for podcasting co-hosts.

**Open the app:** GitLab Pages publishes it from `main`; the address is under **Deploy → Pages** in the GitLab project
(usually https://etlerd.gitlab.io/studiodisplay/).

## Setup

Use **Chrome or Edge** (Windows or Mac). Safari and Firefox can't open a media folder.

1. **Connect the media share** so it shows up on the computer:
   - **Windows:** map the network drive (or open `\\server\share` in File Explorer).
   - **Mac:** Finder → Go → Connect to Server (⌘K), connect, and tick "Remember this password in my keychain".
     It then appears under **Locations** in the Finder sidebar.
2. **Open the app**, press **F1**, click **Choose media folder…** and pick the media folder.
   The status line shows how many files it found.
3. **Loop Video Filename:** click the field and pick the loop video from the list
   (filled in automatically if the folder holds exactly one video without a number).
4. Click **Save**. Press **;** to start the loop video.

The browser remembers the folder. On later visits it asks once for permission:
click anywhere or press any key, then allow. In Chrome, choosing **Allow on every visit** removes even that.

## Naming media files

Start each file name with a two-digit number; anything after it is a label for you:

| Key | Plays | Example names |
|---|---|---|
| **1–9, 0** | Images 01–10 (`.png .jpg .jpeg .gif .webp`) | `01.Taller.png`, `02-announcement.jpg` |
| **a–z** | Videos 01–26 (`.mp4 .mov .avi .webm`) | `01-intro.mp4`, `02.clip.mov` |
| **Numpad 1–8** | Sounds 01–08 over current media (`.mp3 .wav .m4a`) | `01-applause.mp3` |

Images, videos and sounds are numbered separately: key **1** shows image `01…`, key **a** plays video `01…`.
`01` never matches `010…`.

**Changing media:** add, rename or remove files in the folder any time, even while the app is open.
When a key finds nothing, the app re-reads the folder automatically. **F1 → Rescan** forces it.

## Keyboard shortcuts

- **F1** – Settings
- **;** – Loop video
- **1–9, 0** – Images 01–10 · **←/→** – previous/next image
- **a–z** – Videos 01–26 (returns to the loop when finished)
- **Numpad 1–8** – Sounds 01–08
- **Shift+A–Z** – HTML pages 01–26 from the HTML Pages Base URL (default: this project's `html/` folder)
- **F2–F6** – HTML pages from configured URLs
- **Space** – Start/pause timer · **'** – Reset timer
- **F11** – Fullscreen · **Esc** – Exit fullscreen or close settings

## If the media share disconnects

The app shows *"Media folder … not available — reconnect the share, then F1 → Rescan"*.

- **Windows:** open the mapped drive in File Explorer (enter the password if asked), then **Rescan**.
- **Mac:** shares drop after sleep, restarts and network changes. If the share is missing from Locations,
  reconnect it (drag it into Finder **Favorites** once so reconnecting is one click), then **Rescan**.
  To reconnect at login: System Settings → General → Login Items → **+** → select the connected share.
- If the share appears twice on a Mac (e.g. `studiodisplay-media` and `studiodisplay-media-1`),
  eject both, reconnect, then choose the folder again.

## Fallback: Media Base URL

With no folder chosen, the app loads media from **Media Base URL** (e.g.
`https://podcast.uiowa.edu/com/osa/studiodisplay-media/`). A web server can't list its files,
so numbered files must then be named **exactly** `01.png`, `02.mp4`, … with no labels.
SharePoint/OneDrive links don't work. See [HOSTING_GUIDE.md](HOSTING_GUIDE.md).

## Settings storage

Settings live in the browser (localStorage; the folder choice in IndexedDB), so each browser and computer is set up
separately, and clearing browser data resets them.

## Troubleshooting

- **"This browser can't open folders"** – use Chrome or Edge.
- **Key does nothing / "No image starting with 03"** – check the file name starts with `03` and has a supported extension.
- **Mac: picker can't see the share, or access is refused** – System Settings → Privacy & Security →
  Files and Folders → Google Chrome (or Microsoft Edge) → turn on **Network Volumes**.
- More detail: open the browser console (F12, or ⌥⌘I on a Mac).
