[简体中文](README.md) | English

# SAF Bookmarks

> Turn frequently used folders into browser-style bookmarks and expose them to all apps via the Storage Access Framework (SAF).

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-green.svg)]()
[![Kotlin](https://img.shields.io/badge/kotlin-1.9%2B-purple.svg)]()

---

## 📖 Introduction

**SAF Bookmarks** is an Android app that implements a custom `DocumentsProvider`, exposing a user-configured **folder bookmark tree** to the system as SAF roots and document trees.

Any app that invokes `ACTION_OPEN_DOCUMENT` or `ACTION_OPEN_DOCUMENT_TREE` (file managers, scanners, office apps, chat apps, etc.) will see your pre-configured entries in the file picker sidebar. Users can select them directly and persist the URIs for long-term use.

The core problem it solves: **when picking files in any app, you no longer need to dig through layer after layer of directories to find WeChat downloads, QQ files, Download, and other common paths.**

---

## ✨ Features

### Browser-Style Bookmark Management

- **Multi-level bookmark tree**: unlimited nesting of `Root` (category) → `Group` (logical grouping) → `Folder` (folder bookmark)
- **Path input field**: type a path manually, or pick one via the built-in directory browser with real-time validation of existence and readability
- **Plus-button creation**: create new categories, groups, and folder bookmarks
- **Checklist selection**: batch-select multiple folders from the directory tree and save them as bookmarks in one tap
- **Common path templates**: pre-built entries for WeChat Downloads, QQ Files, Download, and other common paths — add with one tap
- **Drag-to-reorder**: freely rearrange bookmark order
- **Custom icons**: each Root can have its own icon for better sidebar recognition

### Dynamic Redirection

- Each bookmark node's `documentId` is **stable and immutable**, while its physical path can be changed at any time
- After changing the target, URIs already persisted by external apps **remain valid**, and content automatically follows the new path
- Ideal for the "dynamic entry" use case: the same bookmark can switch between `A/1` and `B/1`

### External Exposure

- Visible and selectable in any app's SAF file picker
- Can serve as a **folder selection target for scanning apps** (`ACTION_OPEN_DOCUMENT_TREE`)
- Can serve as the **default save directory for other apps** (write capability can be toggled independently)

### Fine-Grained Permission Control

Each bookmark node independently controls two capabilities:

| Toggle | Effect |
|---|---|
| **Allow browse / scan** | Whether it appears in the tree picker and whether reading is permitted |
| **Allow save / write** | Whether it can be used as a save directory and whether file creation/modification is permitted |

- Flags are generated dynamically at query time, so the picker only shows enabled capabilities
- Read/write methods perform a **second validation**, so already-persisted URIs are also rejected once a toggle is turned off

### File Type Badges and Previews

- System icons are applied automatically based on MIME type (archives, images, APKs, videos, etc.)
- Image files support thumbnail previews (compressed according to `sizeHint`, not persisted as long-term disk cache)

### Automatic Cleanup

- Thumbnails, logs, and temp files are cleaned up automatically via LRU / quota / TTL
- **The bookmark tree and user settings are never auto-deleted**
- Executed by WorkManager when **charging + idle**, with zero disruption

---

## 🚀 Quick Start

### Requirements

- Android 8.0 (API 26) or higher
- Primary mode requires **All files access** (`MANAGE_EXTERNAL_STORAGE`)
- Fallback mode supports per-directory SAF authorization (no heavy permission needed)

### Installation

Download the latest APK from [Releases](../../releases) and sideload it.

> ⚠️ Because it uses `MANAGE_EXTERNAL_STORAGE`, this app is **not suitable for Google Play**; sideloading or enterprise distribution is recommended.

### First-Time Setup

1. Open the app and grant "All files access" (you'll be redirected to system settings)
2. Add common paths from the template library with one tap, or tap "+" to enter a path manually
3. Adjust the "Browse / Write" toggles for each bookmark as needed
4. Open the file picker in any app — your bookmark entries will appear in the sidebar

---

## 🏗️ Architecture
