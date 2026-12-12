# Privacy Policy — CJVFX Apps

**Effective date:** December 12, 2026
**Developer:** Carl Justine Dagohoy (CJVFX). Gx Galaxy is published under the project name ZGDNEXT.
**Contact:** carljustinedagohoy@gmail.com

This policy covers these Android apps:

- **CJ Hub** (`com.cjd.ziijhayhub`)
- **Hatch by CJVFX** (`com.cjd.spaceextract`)
- **Pack by CJVFX** (`com.cjd.ziijhaypack`)
- **Dupe by CJVFX** (`com.cjd.ziijhaydupe`)
- **Wake by CJVFX** (`com.cjd.ziijhaywake`)
- **K-Task by CJVFX** (`com.cjd.ktaskzj`)
- **Gx Galaxy** by ZGDNEXT (`com.cjd.gxgalaxy`)

It was written from the apps' actual code and permission lists, not from a template. If a future version changes what an app sends or stores, this page will be updated and the effective date above will change.

## The short version

- **No accounts.** None of the apps asks you to sign up or sign in, and there is no CJVFX server holding your data.
- **No ads and no analytics.** The apps contain no advertising SDK and no analytics or crash-reporting SDK of ours. We do not receive usage statistics, and we do not sell or share personal data — we never receive it in the first place.
- **Your data stays on your phone** unless a feature below clearly sends something to a named third-party service (for example, Wake asking a map service for a route, or Gx Galaxy's optional AI chat talking to the provider *you* chose with *your own* API key).
- **Third-party services see technical data.** Whenever an app makes a network request, the receiving service (for example GitHub, OpenStreetMap, or OSRM) can see your IP address and the request itself, the same as when you visit a website. Those services handle that data under their own privacy policies, linked below.

## What every app does online: update checks

Every app checks for updates by downloading a small public file, `catalogue.json`, from GitHub (`raw.githubusercontent.com/ceejvfx/ceejvfx-apps`; older builds may also try the previous `ziijhayvfx/ziijhay-apps` address). CJ Hub additionally downloads app icons, screenshots, tutorial videos, and the APK files you choose to install, all from GitHub. GitHub therefore receives your IP address and standard request information. Nothing about you, your files, or your usage is included in these requests. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).

The apps can also ask Android to install an update you downloaded (the "install unknown apps" permission). Installation only happens when you tap to install or update, except for CJ Hub's optional "install without prompts" mode, which you must turn on yourself and which uses root or Shizuku on your own device.

## What is stored on your phone

Settings, history, and app data are stored in each app's private storage on your device. Android's own backup feature is enabled for these apps, so if you use Android backup, app settings may be included in the backup **you** control with your Google account. Deleting an app (or clearing its storage in Android Settings) deletes its local data. Because we hold no copy, there is nothing for us to delete on a server — and nothing we can recover for you either.

## Per-app details

### CJ Hub

- Reads which CJVFX apps are already installed (and their versions) so it can show "installed" and "update ready" states. This list is read on the device and is not sent anywhere.
- Downloads the catalogue, icons, screenshots, videos, and APKs from GitHub as described above.
- "Report a problem" and "Send feedback" simply open the public GitHub issues page in your browser. Anything you post there is public and is handled by GitHub.
- Optional root/Shizuku mode installs updates without prompts, on your device only.

### Hatch by CJVFX (ZIP extractor)

- Asks for access to your files ("all files access" on newer Android) so it can open the ZIP/7z/RAR archives you pick and write the extracted files where you choose. Archives are processed entirely on your phone; their contents are never uploaded.
- Optional root/Shizuku mode writes extracted files into game folders (`Android/data`, `Android/obb`) that Android normally blocks. This happens locally.
- Keeps a local history and a lifetime "space saved" counter. Notifications show extraction progress.

### Pack by CJVFX (game packer)

- Asks for access to your files so it can read a game's `Android/data` and `Android/obb` folders (via root/Shizuku where Android requires it) and write pack files, backups, and restored files where you choose. Packing, fingerprinting (SHA-256), and restoring all happen on your phone.
- A pack file only leaves your phone if **you** share it with someone. Pack files contain copies of the game files you packed, so share them only with people you trust.
- Keeps a local history. Notifications show packing/restoring progress.

### Dupe by CJVFX (duplicate finder)

- Asks for access to your photos, videos, audio, and storage so it can scan for exact duplicate files. Scanning and content hashing happen entirely on your phone; file names and contents are never uploaded.
- Removes only the extra copies you review and confirm. In Normal mode on Android 11+, removed files go to the system trash first; in optional Shizuku/Root modes removal is permanent, and the app says so before you confirm.
- Keeps local scan settings/history. Notifications show scan and removal progress.

### Wake by CJVFX (stop alarm)

Wake is the one app that uses your location, so this section is detailed:

- **Precise location, only while you use it.** With your permission, Wake reads GPS/network location while the app is open and while a trip or watch you started is running (shown by an ongoing notification). Wake does **not** declare Android's background-location permission, and it does not track you when no trip/watch is running.
- **Saved places and trip history stay on your phone** (names, coordinates, wake radius, trip stats). They are not uploaded to us — there is no server.
- **Map tiles:** the map is drawn from OpenStreetMap tiles (`tile.openstreetmap.org`), including offline map downloads you request. The tile server sees your IP address and which map area you viewed or downloaded.
- **Place search:** when you search for a place by name, your search text is sent to Nominatim (`nominatim.openstreetmap.org`), OpenStreetMap's search service.
- **Routes:** when you ask for a road route, the start and destination coordinates are sent to the public OSRM routing server (`router.project-osrm.org`).
- **Weather (tap-only):** Wake never checks the weather on its own. Only when you tap the weather button does Wake send coordinates (rounded to 4 decimal places) to Open-Meteo (`api.open-meteo.com`) to fetch the current temperature for that place. Open-Meteo handles the request under its [terms](https://open-meteo.com/en/terms). If you never tap weather, nothing is sent to Open-Meteo.
- OpenStreetMap, Nominatim, and OSRM handle requests under the [OpenStreetMap Foundation privacy policy](https://osmfoundation.org/wiki/Privacy_Policy). Coordinates sent for a route or search can reveal where you are going, so use the offline features (saved places, cached routes, downloaded maps, and the wake alarm itself, which needs no internet) if that matters to you.
- **Sharing:** a trip snapshot is shared only when you tap Share and pick the receiving app; what you share then is governed by that app. Links that open Google Maps or OpenStreetMap in your browser are only followed when you tap them.
- Full-screen wake alerts, vibration, sound, boot restart of an active watch, and the Quick Settings tile all operate locally.

### K-Task by CJVFX (app hibernator)

- Reads the list of installed apps and, with your permission, Android's usage-access statistics (which apps were used recently) to label apps "Recommended", "No need", or "Hibernated". This is read on the device and not sent anywhere.
- **Accessibility service (no-root mode):** if you enable it, K-Task uses Android's accessibility API to open each selected app's system Settings page and tap "Force stop" for you, one app at a time. To do that it can see the content of the Settings screens it operates on. It does not read your messages, passwords, or other apps' content, and nothing it sees leaves your phone. You can turn the service off at any time in Android Settings.
- Optional root/Shizuku mode force-stops apps directly and can show per-app memory (PSS) read from the system. Local only.
- Your Safe list and settings are stored locally. A background guard, if you enable it, restarts after reboot to keep hibernated apps asleep.

### Gx Galaxy (game space, by ZGDNEXT)

Gx Galaxy has the widest feature set, so it touches the most sensitive Android capabilities. Every one of them is optional, asked for one by one in the setup wizard, and used on your device:

- **Installed apps and usage access:** to build your game library and playtime stats. Read locally, not sent anywhere.
- **Draw over other apps (overlay):** the in-game floating bar and tools.
- **Accessibility service:** used for the no-root force-stop automation and for input mapping / macro features you configure. It can see window content of the screens it operates on; nothing it sees leaves your phone. Macro/auto-clicker features carry a ban risk in some games, which the app warns about before you enable them.
- **Notification access:** if you enable it, Gx Galaxy reads incoming notifications to show or block them while you play (quick reply / do-not-disturb features). Notification content stays on your device.
- **Local VPN (network guard):** the optional per-app network guard uses Android's VPN interface **on your phone only** to block selected apps' traffic. There is no remote VPN server, and your traffic is not sent to us or to any third party through it.
- **Camera and microphone:** only for the facecam/screen-recording features you start. Recordings and screenshots are saved to your phone's Movies/Pictures folders (`GxGalaxy`). Nothing is uploaded.
- **Screen capture:** screenshots, recording, the magnifier, and the screen translator capture the screen only when you use those features.
- **On-device OCR and translation (Google ML Kit):** text recognition runs on your phone. Translation language packs are downloaded once from Google when you first use a language pair; the text you translate is processed on the device. ML Kit is a Google library and its model downloads and any diagnostics it performs are governed by [Google's privacy policy](https://policies.google.com/privacy) and the [ML Kit terms](https://developers.google.com/ml-kit/terms). We receive nothing from it.
- **AI Chat (optional, your own key):** if you use it, your messages are sent directly from your phone to the OpenAI-compatible endpoint **you** entered (the default suggestion is OpenAI's `api.openai.com`), using the API key **you** pasted. No key ships with the app, and nothing passes through a server of ours. Your key is stored only in the app's private storage and is excluded from Gx Galaxy's own backup export. The provider you choose handles your messages under its own policy. If you enter an `http://` endpoint, your key and messages travel unencrypted — the app warns about this.
- **Mini browser:** the in-game mini browser opens DuckDuckGo (`duckduckgo.com`) in a WebView; your searches go to DuckDuckGo under [its privacy policy](https://duckduckgo.com/privacy).
- **Root/Shizuku extras:** optional features (freeze apps, clear caches, refresh-rate/DPI/firewall tweaks, floating real apps) run shell commands on your own device with the access you granted.
- Player name, profiles, playtime, achievements, notes, and settings are stored locally.

## Root and Shizuku, in plain words

Several apps offer optional root or Shizuku modes. These give the app powerful, system-level access **on your own phone** (for example, writing into game folders or force-stopping apps). They do not send your data anywhere, but they can change or delete files if misused, so the apps label permanent actions before you confirm them. Only enable these modes if you understand them, and only install the apps from the official GitHub (`github.com/ceejvfx`) so the code matches this policy — the source code of every app is public there.

## Children

These apps are general-purpose utilities and are not directed at children. They collect no personal data from anyone, including children.

## Your choices and rights

Because we do not collect or hold personal data, there is no account to access, correct, export, or delete with us. You control everything locally: revoke any permission in Android Settings, turn off the accessibility/notification/VPN services, clear an app's storage, or uninstall it. For data held by third parties named above (GitHub, OpenStreetMap/OSRM, Open-Meteo, Google, DuckDuckGo, or your chosen AI provider), contact that provider under its policy. Questions about this policy: carljustinedagohoy@gmail.com.

## Changes to this policy

If an app's data practices change (for example, a new online feature), this page will be updated before or with that release, and the effective date at the top will change. The same text is kept in the public repository at `github.com/ceejvfx/ceejvfx-apps` (`PRIVACY.md`) and on the portfolio site.
