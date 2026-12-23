# SetEngine

A desktop toolkit for DJs. Download tracks, find out what's playing in a set, analyze your crate, and build setlists that mix in key.

Paste a link to a song, playlist, or album from YouTube, YouTube Music, Spotify, SoundCloud, Deezer, or Tidal and the download starts. Beyond downloading, SetEngine fingerprints a recorded DJ set to recover its tracklist, detects BPM and musical key offline, surfaces harmonically compatible tracks for mixing, and sequences setlists by Camelot key compatibility.

It uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) under the hood, and [spotdl](https://github.com/spotDL/spotify-downloader) for Spotify links when it's installed. The macOS app comes with everything it needs built in; on Windows and Linux you install the tools once during setup.

**macOS · Windows · Linux**

---

## What it does

SetEngine has five areas:

1. **Download.** Paste a link to a song, playlist, or album from YouTube, YouTube Music, Spotify, SoundCloud, Deezer, or Tidal and it downloads MP3s. It works out the source and whether it's a single track or a full list from the link itself.
2. **Set Extraction** (beta). Paste a link to a recorded YouTube or SoundCloud DJ set and it identifies the tracks that were played, then lets you download each one or grab the whole set.
3. **Set Maker.** Analyze a folder of your music for BPM and key, rate your tracks, and build a setlist that's ordered to mix in key. Import and export playlist files.
4. **Match Maker.** Load in your library and get mixing suggestions for any track you pick. Tier 1 is the same key, Tier 2 is one semitone away, and you choose how far apart the BPMs are allowed to be.
5. **Crate Sorter.** Load one or more folders of local audio, pick destination folders ("crates"), and step through each track with a seekable player and keyboard shortcuts, copying tracks into the crates you choose without moving or deleting the originals.

## Features

- **Paste and download.** Drop a link from YouTube, YouTube Music, Spotify, SoundCloud, Deezer, or Tidal. SetEngine works out whether it's one track or a whole playlist or album. SoundCloud albums and playlists (`/sets/…`), Spotify album links, and YouTube Music album pages or album playback links download the collection track by track.
- **Spotify too.** Spotify links download from the same box. With spotdl installed it does the work; without it, SetEngine finds and checks the same recording on YouTube itself.
- **Deezer and Tidal links.** Neither service allows downloads, so SetEngine reads what the link names, finds the same recording on YouTube or SoundCloud, checks the title, artist, version, and length against the link, and downloads that. The file is tagged with the album and cover from the link. A track it can't verify is skipped instead of being replaced with a near match. Tidal playlists are limited to their first 50 tracks, which is all Tidal's public page lists.
- **Download queue.** Up to 5 downloads run at once, and they go faster when aria2c is installed.
- **Set Extraction.** Paste a link to one recorded DJ set on YouTube or SoundCloud (including SoundCloud mobile share links). SetEngine reads timestamped tracklists from the description, plus chapters and comment tracklists on YouTube. It checks complete-looking lists against the audio, identifies missing tracks, and prepares verified individual recordings for preview and download. Playlists and profiles are not supported here. Recognition needs **no API key, no account, no cost.** Your machine computes the fingerprint and sends only that; your audio is never uploaded.
- **BPM and key detection.** It works out the BPM and key of your local files right on your computer, double-checks the BPM against Deezer's free database, and writes both into the file's tags.
- **Match Maker.** Pick a track and see what mixes well in key, grouped by how close the keys sit on the Camelot wheel and filtered by how far apart the BPMs can be.
- **Set Maker.** Build setlists where every transition stays in key, star-rate your tracks, and import or export playlist files.
- **Crate Sorter.** Work through local audio folders in alphabetical order with a seekable player and keyboard shortcuts, copying tracks non-destructively into destination crates.

## Install on macOS

**[Download SetEngine.dmg](https://github.com/theodoreiulian/set-engine/releases/latest/download/SetEngine.dmg)**, open it, and drag **SetEngine** onto **Applications**. That's the whole install.

- Works on macOS 12 (Monterey) and later, on both Apple Silicon and Intel Macs. It is one download for both.
- Nothing else to install. yt-dlp, ffmpeg and a small JavaScript runtime are inside the app, and SetEngine keeps its yt-dlp up to date by itself.
- It updates itself too. When a new version is out, SetEngine tells you what's new and asks; nothing changes until you click **Update & Restart**.
- Spotify links work too. If you happen to have [spotdl](https://github.com/spotDL/spotify-downloader) installed SetEngine uses it, but you don't need it.

### The first time you open it

SetEngine isn't signed with a paid Apple developer certificate, so macOS won't open it on a plain double-click the first time. You only do this once:

1. Double-click SetEngine. macOS says it could not verify the app. Click **Done**.
2. Open **System Settings → Privacy & Security** and scroll down to the message about SetEngine.
3. Click **Open Anyway**, then confirm.

On macOS 12–14 you can instead right-click the app and choose **Open**. After that it opens normally.

### Updating

You don't need to download anything again. SetEngine checks for a new version when it opens and every hour while it runs. When there is one, it shows you what changed and asks:

- **Update & Restart** downloads the new version, checks it, and restarts into it, usually within a minute. Your settings, downloads and library are kept. If you have downloads running, it asks before restarting.
- **Later** closes the prompt. An **Update available** button stays in the sidebar until you're ready, and **Settings → Updates** can check by hand.

If a new version ever fails to start, SetEngine puts the previous one back by itself and tells you. Updates don't need the "Open Anyway" step; that's only for the very first install.

SetEngine 1.0.1 and earlier can't update themselves. If you have one of those, download `SetEngine.dmg` once more and drag it onto Applications, replacing the old copy. From then on it keeps itself current.

## Run from source (Windows, Linux, or development)

```bash
# macOS / Linux
git clone https://github.com/theodoreiulian/set-engine.git
cd set-engine
npm run setup

# Windows
.\scripts\setup.ps1
```

The setup script checks Node.js (18 or newer), installs the app's dependencies, and makes sure the tools SetEngine relies on are present:

| Tool    | Required | Purpose                                            |
|---------|----------|----------------------------------------------------|
| yt-dlp  | **yes**  | Downloads audio from YouTube                       |
| ffmpeg  | **yes**  | Converts downloads to MP3 and reads audio for BPM and key detection |
| aria2c  | optional | Faster downloads                                   |
| spotdl  | optional | Spotify downloads (without it, Spotify links are matched on YouTube) |

Missing tools? The setup script prints the exact install commands for your platform. Once everything is green:

```bash
npm start
```

## Building the macOS installer

```bash
npm run dist:mac
```

This produces `out/make/SetEngine.dmg`, the same file the releases page serves. It runs three steps: `scripts/fetch-tools.mjs` downloads and checksums the tools that ship inside the app (and compiles QuickJS), Electron Forge builds one universal app for Apple Silicon and Intel, and `scripts/make-dmg.mjs` wraps it in a disk image with the styled install window. It needs macOS with the Xcode Command Line Tools and `python3`. The first run downloads about 150 MB of tools and sets up [dmgbuild](https://github.com/dmgbuild/dmgbuild); later runs reuse both from `vendor/`.

The install window's artwork lives in `assets/dmg/`. To change it, edit `scripts/icon/make-dmg-background.mjs` (or the positions in `assets/dmg/layout.json`) and run `node scripts/icon/make-dmg-background.mjs`.

`npm run install-app` is the shortcut for your own machine: it builds for your Mac's architecture only and copies the app straight into `/Applications`. That copy is a snapshot of your checkout and doesn't update itself; install the DMG instead if you want to follow releases.

### Releases

**Every merge to `master` is a release.** The workflow in `.github/workflows/release.yml` builds the app, publishes a GitHub Release with `SetEngine.dmg` (for new users), `SetEngine-mac.zip` and `latest-mac.json` (what installed copies update from), and every installed copy offers the update to its user within the hour. Nobody bumps a version or pushes a tag:

- The version is `MAJOR.MINOR` from `package.json` plus the number of commits, so it goes up by itself. Change `MAJOR.MINOR` in `package.json` when a release deserves it.
- The release notes users see under "What's new" are the commit subjects since the last release. With squash merges that is one PR title per line, so title PRs for the people using the app.
- Merges that only touch the website, Markdown files or the recognition harness don't publish anything.

The in-app updater is in `src/main/app-updater.js`; [CLAUDE.md](CLAUDE.md#self-update--every-merge-to-master-ships) explains how it swaps the app safely without a Developer ID and how to test an update locally without publishing one.

### Signing

Without an Apple Developer ID the build is ad-hoc signed, which is why first launch needs the "Open Anyway" step above. With a Developer ID Application certificate in your keychain, set these before `npm run dist:mac` and the app is signed with the hardened runtime and notarized:

```bash
export APPLE_SIGNING_IDENTITY="Developer ID Application: Your Name (TEAMID)"
export APPLE_ID="you@example.com"
export APPLE_APP_PASSWORD="app-specific-password"
export APPLE_TEAM_ID="TEAMID"
```

This path is configured in `forge.config.js` but **has not been run yet**, because it needs a paid Apple Developer account. Expect to adjust it the first time. The disk image itself then needs notarizing and stapling too (`xcrun notarytool submit out/make/SetEngine.dmg --wait`, then `xcrun stapler staple out/make/SetEngine.dmg`).

## Usage

1. **Download.** Paste a YouTube, YouTube Music, Spotify, SoundCloud, Deezer, or Tidal link, pick where to save it, and hit DOWNLOAD.
2. **Download Queue.** Watch progress, retry anything that failed, cancel, or clear finished items.
3. **Set Extraction.** Paste a set link, let it work out the tracklist, then download individual tracks or the whole set.
4. **Set Maker.** Analyze a folder for BPM and key, rate your tracks, and build a setlist that's ordered to mix in key.
5. **Match Maker.** Load your library and see what mixes with any track.
6. **Crate Sorter.** Load folders of local audio, pick destination crates, listen through your tracks, and copy each one into the crates you choose.

Where downloads get saved is set right on the Download page. Everything else lives in **Settings**:

- **Bitrate.** 128, 192, or 320 kbps.
- **Filename format.** Either *Title* or *Title and Artist*. Either way, the artist is always saved into the file's tags.
- **Set Extraction.** A toggle for whether to use the uploader's own tracklist when one exists (leave it on), and how confident a match has to be before it's kept. There is no engine to choose and no key to enter — that's deliberate.

  A caveat worth knowing: identification talks to an endpoint that isn't a published API, so it can stop working without warning. If it does, sets with a published tracklist keep working; the rest can't be identified until it's fixed.

Downloads run 5 at a time. That's fixed, to stay under YouTube's limits, so it isn't something you set.

> **Heads up:** Set Extraction is still in beta. It names tracks by listening to the audio, which doesn't always get it right. Unreleased IDs, bootlegs, mashups, and heavily-edited tracks often can't be matched. Treat the tracklist as a starting point.

## Architecture

Electron app with strict context isolation across three tiers:

| Tier         | Path             | Role                                                        |
|--------------|------------------|-------------------------------------------------------------|
| Main process | `src/main.js` + `src/main/` | binary orchestration, IPC, recognition HTTP, local and stream audio protocols |
| Preload      | `src/preload.js` | `contextBridge` API contract (`window.setengine`)           |
| Renderer     | `src/renderer/`  | vanilla JS, no framework; a small page router                |

Key modules:

- `ytdlp-wrapper.js` / `spotdl-wrapper.js`: the only modules that spawn the binaries; shared output-filename templating
- `catalog-sources.js` / `catalog-wrapper.js`: read what a Deezer, Tidal, or (when `spotdl` is not installed) Spotify link names, then match, verify, download, and tag that recording from YouTube or SoundCloud
- `download-manager.js`: download queue and concurrency (engine chosen per item's source)
- `extraction-manager.js` + `set-extractor.js`: the Set Extraction job system and per-job pipeline
- `shazam/`: on-device fingerprinting + the recognition lookup
- `tracklist-sources.js`: pulls a published tracklist out of YouTube chapters / comments and YouTube or SoundCloud descriptions
- `track-match.js`: resolves a recognized or catalog "Artist Title" to ranked, verified candidates across YouTube Music, YouTube, and SoundCloud so failed downloads can fall back to another verified source
- `key-bpm-detector.js` / `audio-analyzer.js` / `dsp.js`: offline BPM and key detection and feature extraction
- `set-maker.js`: harmonic-mixing setlist algorithm
- `sources.js`: URL classification. `stream-resolver.js`: remote audio preview protocol
- `app-updater.js` / `update-feed.js`: SetEngine's own updates: check the release manifest, then download, verify and swap in the new app when the user says so

See [CLAUDE.md](CLAUDE.md) for detailed architecture notes.

## Website

The project's landing page lives in `site/` as plain HTML, CSS and JavaScript with no build step. Preview it with `python3 -m http.server --directory site`, and host the folder as-is on any static host.

The public website is **https://set-engine.com/**, hosted on Netlify. Publish the
entire `site/` directory, including `robots.txt`, `sitemap.xml`, and `_redirects`.
The redirect file consolidates `/index.html` onto `/`; Netlify handles HTTPS and
the `www` domain redirect.

For Google Search Console, verify ownership of `set-engine.com`, then open
**Sitemaps** and submit **https://set-engine.com/sitemap.xml** after deploying.
Use **URL inspection → Test live URL** on the homepage, then **Request indexing**.
The sitemap lists the one canonical homepage; section anchors and the GitHub
download are not separate website pages. Add any future public HTML pages to
the sitemap with their own canonical URLs. A `lastmod` date is deliberately
omitted rather than publishing a date that becomes stale or changes without a
content update.

The homepage includes WebSite and SoftwareApplication JSON-LD describing the
actual free app. It has no invented ratings or reviews; software rich results
also require real review data, so the markup alone does not qualify it for
those results. Search Console can track indexing, impressions, clicks and
queries after publication; a sitemap and metadata do not guarantee rankings.

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[MIT](LICENSE)
