<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.svg">
    <img src="docs/images/logo-light.svg" width="380" alt="The logo of Veydan Notes: Thoughts. Ideas. Knowledge.">
  </picture>
</p>

<h1 align="center">Veydan Notes</h1>

<p align="center">
  <b>Notes with end-to-end encrypted sync.</b><br>
  Markdown notes that live on your disk, sync through storage you own, and work on your computer and phone.
</p>

<p align="center">
  <a href="https://github.com/veydanproject/Veydan-Notes/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/veydanproject/Veydan-Notes?style=flat-square&color=e0962a&label=release"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/Windows%20·%20macOS%20·%20Linux%20·%20Android-0b0d14?style=flat-square">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-0b0d14?style=flat-square"></a>
</p>

<p align="center">
  <sub>15 languages: English · Deutsch · Español · Français · Italiano · Polski · Русский · Українська · Português (Brasil) · Türkçe · Bahasa Indonesia · Tiếng Việt · 简体中文 · 日本語 · 한국어</sub>
</p>

<p align="center">
  <a href="https://github.com/veydanproject/Veydan-Notes/releases/latest"><b>Download</b></a> ·
  <a href="https://play.google.com/store/apps/details?id=net.veydan.notes">Google Play</a> ·
  <a href="#features">Features</a> ·
  <a href="#on-your-phone">On your phone</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="docs/DEVELOPMENT.md">Build from source</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.jpg">
  <img alt="Veydan Notes: a note with a photo on the computer and a checklist on a phone" src="docs/images/hero-light.jpg">
</picture>

## Why Veydan Notes

- **Your notes are files.** Every note is a plain Markdown file in a folder
  you choose. Open it in any editor, back it up any way you like — nothing is
  locked inside the app.
- **Sync without giving your notes to anyone.** Sync goes through your own
  folder, S3 bucket or WebDAV share, and everything is encrypted on the
  device first. There is no Veydan cloud and no account.
- **Nothing gets lost.** Every save keeps the previous version: compare,
  restore or merge any of them.
- **Computer and phone.** Windows, macOS, Linux and Android, with the same
  notes everywhere.

## Features

### Write in Markdown, see it formatted

A rich editor with headings, **tables**, checklists, quotes, code blocks,
links and images — or switch to the raw Markdown source with one click.
Paste or drop a picture or a file and it becomes an attachment.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screen-checklist-dark.webp">
  <img alt="A note with a checklist and colored tags" src="docs/images/screen-checklist-light.webp">
</picture>

### Organise your way

- **Folders and subfolders**, **colored tags** (a tag like `status/todo`
  groups into "status"), **pins** and an **archive**.
- **Smart views** — saved filters: by tags, folder, open tasks, attachments,
  or what changed in the last days.
- **Wiki links** — type `[[` to link another note; every note shows what
  links to it.
- **Templates** — any note in the `Templates` folder becomes a template with
  `{{date}}`, `{{time}}` and `{{title}}` filled in.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screen-trip-dark.webp">
  <img alt="A hiking plan with a photo, in the Travel folder" src="docs/images/screen-trip-light.webp">
</picture>

### A table of all your notes

Switch the list to a **table**: tags become columns (status, project, area…),
so a pile of notes turns into a tracker you can sort.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screen-table-dark.webp">
  <img alt="The table view: tags as columns" src="docs/images/screen-table-light.webp">
</picture>

### Find anything, keep everything

- **Full-text search** across every note, and find & replace inside one.
- **Version history** — compare any two versions line by line, restore one,
  or merge pieces of an old version back in.
- **Safe sync conflicts** — if two devices change the same lines, nothing is
  thrown away: you choose per piece what to keep.
- **Crash-safe drafts** — unsaved text comes back after an unexpected close.
- **Trash** — a deleted note waits there until you restore it or empty it.
- **Edits from outside** — change a file in another editor and the app picks
  it up.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screen-search-dark.webp">
  <img alt="Full-text search: the found words are highlighted" src="docs/images/screen-search-light.webp">
</picture>

### Capture in a second

A **quick-capture window** from the tray or the command palette: type, pick a
folder or tags, or take the text from the clipboard, and save with
<kbd>Ctrl</kbd>+<kbd>Enter</kbd>. The **command palette** reaches every
action from the keyboard.

### Import and export

Import Markdown and text files or whole folders (front matter and images
come along). Export to a folder or a ZIP — Markdown with your attachments,
optionally **encrypted with a passphrase**.

## On your phone

The Android app has the same notes, folders, tags and editor, plus photo and
file attachments straight from the phone. Share a text, a photo or a file
from any other app and it becomes a new note. On an unfolded phone or a small
tablet the list and the open note stand side by side.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/phones-dark.webp">
  <img alt="Veydan Notes on Android: the list, a note with a photo, a table and the folders" src="docs/images/phones-light.webp">
</picture>

## Sync between your devices

Settings → Sync. Create a vault in an empty place you control, then join it
from your other devices with the same passphrase:

- **a folder** that Dropbox, Seafile, Syncthing or any cloud client mirrors
  (on a computer);
- **an S3-compatible bucket** (AWS S3, MinIO, Cloudflare R2…);
- **a WebDAV share** (Nextcloud and others).

## Download

Get the latest version from the
**[releases page](https://github.com/veydanproject/Veydan-Notes/releases/latest)**.
Under its icon the app is called **vNotes**.

| Platform | What to download |
|---|---|
| **Windows** 10 and 11 (x64) | the `.exe` installer (or the `.msi`) |
| **macOS** — Apple Silicon | the `.dmg` marked `aarch64` |
| **macOS** — Intel | the `.dmg` marked `x64` |
| **Linux** (x64) | `.AppImage`, or `.deb` / `.rpm` for your distribution |
| **Android** 8.0 and newer (64-bit ARM) | [Google Play](https://play.google.com/store/apps/details?id=net.veydan.notes), or the `.apk` |
| **iPhone** | not on the App Store yet (the `.ipa` of a release is signed for the store: it does not install by itself). Until then the same notes are in [Veydan Space for iPhone](https://apps.apple.com/app/id6836577843) |

The macOS app is signed with our Developer ID and notarized by Apple.

The app updates itself when a new version comes out. Installed from a
`.deb` or `.rpm`? The app tells you about the new version, and you install it
from the releases page. An app from a store is updated by the store.
Every release comes with a short note of what is new, improved and fixed:
read it on the releases page before you update.

## Privacy

- **No account, no telemetry.** The app talks to your own sync storage, to
  GitHub to check for updates and, about once a day, to a Veydan server or
  GitHub for the signed list of app versions that must be updated; that
  request carries no key and nothing you wrote.
- **Connections** to your sync storage and for updates offer a post-quantum
  key exchange (X25519 with ML-KEM-768, the NIST standard FIPS 203), used
  whenever the server supports it.
- **Sync storage only ever sees ciphertext** — notes and attachments are
  encrypted on the device (XChaCha20-Poly1305, with a key derived from your
  passphrase by Argon2id) before they leave it.
- **On the device, notes are plain Markdown files** — that is what keeps them
  yours and readable anywhere. Protect the disk with full-disk encryption.
- **App lock** — a PIN or password, with auto-lock, and after three wrong
  tries a wait that grows each time; it locks the app window, it does not
  encrypt files.

## The Veydan family

| | App | What it is |
|---|---|---|
| <img src="docs/images/logo.png" width="36" alt=""> | **Veydan Notes** | Markdown notes with end-to-end encrypted sync |
| <img src="https://raw.githubusercontent.com/veydanproject/Veydan-Pass/main/docs/images/logo.png" width="36" alt=""> | [Veydan Pass](https://github.com/veydanproject/Veydan-Pass) | Passwords and one-time codes, encrypted and synced |
| <img src="https://raw.githubusercontent.com/veydanproject/Veydan-Chat/main/docs/images/logo.png" width="36" alt=""> | [Veydan Chat](https://github.com/veydanproject/Veydan-Chat) | End-to-end encrypted chat on Nostr |
| <img src="https://raw.githubusercontent.com/veydanproject/Veydan-Space/main/docs/images/logo.png" width="36" alt=""> | [Veydan Space](https://github.com/veydanproject/Veydan-Space) | All of them in one workspace, plus browser profiles, proxies and SSH |

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/veydanproject/Veydan-Notes/issues).
Developers: see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for building from
source.

## License

Copyright © 2026 **Veydan Project**.

Developed by **Rookbeam Technologies LLC**, USA.

Veydan Notes is **free and open-source** software under the
[GNU Affero General Public License, version 3](https://www.gnu.org/licenses/agpl-3.0.html) (`AGPL-3.0-only`):
see [`LICENSE`](LICENSE), the copyright, the additional terms and the commercial
licence in [`NOTICE.md`](NOTICE.md), a summary in [`LICENSE-SUMMARY.md`](LICENSE-SUMMARY.md)
and the licences of what it is built from in
[`THIRD-PARTY-LICENSES.md`](THIRD-PARTY-LICENSES.md).
