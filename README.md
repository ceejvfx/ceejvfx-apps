# ZiiJhay Apps

<p align="center">
  <a href="https://github.com/ziijhayvfx/ziijhay-apps/releases"><img src="https://img.shields.io/github/downloads/ziijhayvfx/ziijhay-apps/total?style=for-the-badge&color=8B5CF6&label=DOWNLOADS" alt="Total downloads"></a>
  <a href="https://github.com/ziijhayvfx/ziijhay-apps/releases/latest"><img src="https://img.shields.io/github/v/release/ziijhayvfx/ziijhay-apps?style=for-the-badge&color=22D3EE&label=LATEST%20RELEASE" alt="Latest release"></a>
  <a href="https://github.com/ziijhayvfx/ziijhay-apps/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ziijhayvfx/ziijhay-apps?style=for-the-badge&color=0EA5E9" alt="License: MIT"></a>
</p>

Small, lightweight Android apps made by **Carl Justine Dagohoy (ZiiJhayy)** — built for real problems on real phones, especially phones with small storage. Every app is free, tiny (about 100–250 KB), works on **Android 8.0 and up**, and is explained in simple words inside the **ZiiJhay Hub** app.

The easiest way to get everything: install **ZiiJhay Hub** first — it lists all the apps, explains each one, and keeps them updated. Or download any app directly from the links below.

---

## <img src="images/ziijhayhub.png" alt="ZiiJhay Hub icon" width="48"> ZiiJhay Hub

**All of ZiiJhay's apps in one place.**

ZiiJhay Hub is the front door: it lists every app, says what each one is for and why you need it, shows a step-by-step guide for each, and tells you when an update is ready — with the What's new notes before you download.

**[Download ZiiJhayHub.apk](https://github.com/ZiiJhay/ziijhay-apps/releases/download/hub-v0.1/ZiiJhayHub.apk)** · v0.1 · ~103 KB · Android 8.0+

---

## <img src="images/ziijhayhatch.png" alt="ZiiJhayHatch icon" width="48"> ZiiJhayHatch

**Open big ZIP files, even with almost no free space.**

A normal extractor needs room for the ZIP *and* everything inside it at the same time. ZiiJhayHatch works the other way: as each file comes out and is checked, the ZIP itself gets smaller — so a 60 GB game ZIP no longer needs 120 GB free, only room for the largest single file inside.

Why you need it:
- Made for phones with small storage: the app itself is tiny and keeps working in the background with a progress notification
- Safe by design: every file is checked as it comes out; if a file is damaged, it stops and keeps the rest of the ZIP safe (and a rescue mode can save the files that are still good)
- Can save files straight into a game's folder on newer Android, using root or Shizuku
- Also lists what is inside 7z and RAR files, with a queue for opening several ZIPs one after another

**[Download ZiiJhayHatch.apk](https://github.com/ZiiJhay/ziijhay-apps/releases/download/hatch-v0.1/ZiiJhayHatch.apk)** · v0.1 · ~235 KB · Android 8.0+

---

## <img src="images/ziijhaypack.png" alt="ZiiJhayPack icon" width="48"> ZiiJhayPack

**Pack a game's files into one shareable file — no re-downloading.**

ZiiJhayPack takes a game's big folders (Android/data and Android/obb) and squeezes them into one pack file you can share with a friend or keep as a backup. On the other phone, it puts the files back in the right folders and checks every single one — so nobody has to download the whole game again.

Why you need it:
- Game data can be many gigabytes; downloading it again is slow and eats mobile data
- Every file is checked with a fingerprint (SHA-256), so a broken or half-downloaded pack is caught before it touches your game
- Reaches the game folders on newer Android with root or Shizuku, with a step-by-step guide inside the app
- Backs up your current files before restoring, warns you if a pack was made for a different game version, and can split packs into parts for easy sharing

**[Download ZiiJhayPack.apk](https://github.com/ZiiJhay/ziijhay-apps/releases/download/pack-v0.1/ZiiJhayPack.apk)** · v0.1 · ~243 KB · Android 8.0+

---

## <img src="images/ziijhaydupe.png" alt="ZiiJHayDupe icon" width="48"> ZiiJHayDupe

**Find exact copies of the same file and remove the extras safely.**

ZiiJHayDupe finds copies of the same file on your phone — even when one is called "1. Example.mp3" and the other "Example.mp3" — and removes the extra copies. Only exact copies count: the size and the contents must be identical, whatever the files are called, so different songs that share a name are never marked.

Why you need it:
- Copies pile up quietly — the same song downloaded twice, photos saved again and again. ZiiJHayDupe finds them by their contents, not their names
- Safe by design: one copy in every group always stays, you review before anything is removed, and in Normal mode on Android 11 and up removed files go to the system trash first
- Works three ways — Normal (no root), Shizuku, or Root. In Shizuku and Root modes removal is permanent (no trash), and the app says so plainly
- Clean names tab batch-removes track numbers and copy marks ("27. You Don't Know Me.mp3" → "You Don't Know Me.mp3") with a preview; collisions are skipped, never overwritten
- Scans and removals keep running in the background with a progress notification while you use other apps

**[Download ZiiJHayDupe.apk](https://github.com/ziijhayvfx/ziijhay-apps/releases/download/dupe-v0.8/ZiiJHayDupe.apk)** · v0.8 · ~692 KB · Android 8.0+

---

## How installing works

1. Tap a **Download** link above and save the `.apk` file.
2. Open the file and allow installing from your browser/files app if Android asks.
3. That's it — the apps are small and need no account.

**Updates:** the apps quietly check this repository for newer versions (only when you are online). When one is ready, you will see an **Update found** card with the What's new notes and a choice to download or skip. You can also let **ZiiJhay Hub** handle all updates for you.

## For developers

`catalogue.json` in this repository is the machine-readable app list the ZiiJhay Hub reads (names, descriptions, tutorials, versions, and download links). The source code of the apps lives in Carl's private repositories.

## Author

**Carl Justine Dagohoy** — ZiiJhayy · BS Computer Engineering student and developer, Philippines · [Portfolio](https://portfolio-cjd.netlify.app/) · [GitHub profile](https://github.com/ZiiJhay)
