# CJVFX Apps — Google Play Store Readiness Checklist

**Prepared:** December 12, 2026 · **Status: checklist only — nothing submitted, no Play account touched.**
**Scope:** CJ Hub, Hatch/Pack/Dupe/Wake/K-Task by CJVFX, Gx Galaxy (ZGDNEXT).
**Verified from:** each app's `AndroidManifest.xml` + `app/build.gradle` in `~/workspace` on Dec 12, 2026, plus Google's published target-API requirement (see Sources).

## Bottom line first

- **No app can be submitted as-is.** All seven target **API 34**; since **Aug 31, 2026** new Play apps must target **API 36** (Android 16). That bump is job #1 for every app, with real behavior changes to test (edge-to-edge, predictive back, foreground-service and permission tightening).
- **Recommended submission order (lowest policy risk first):** Wake → Dupe → Hatch/Pack → K-Task → Gx Galaxy. **CJ Hub probably never**: an app whose core job is downloading/installing other APKs from outside Play conflicts with Play's rules on alternative app stores and self-updating; keep Hub as the GitHub-only front door.
- **A "Play flavor" is likely needed** for the privileged features (root/Shizuku shell, accessibility automation, install-packages). Decide per app: strip/gate those in the Play build, or submit as-is and expect declaration reviews and possible rejection.
- Privacy policy is done: `PRIVACY.md` in `ceejvfx-apps` + `privacy.html` on the portfolio (pending Netlify deploy). Play requires a public privacy-policy URL for every app — use the portfolio URL once live, GitHub URL as backup.

## Current state per app (verified Dec 12, 2026)

| App | Package | Source version | minSdk | targetSdk | Signing in gradle | Third-party SDKs |
|---|---|---|---|---|---|---|
| CJ Hub | `com.cjd.ziijhayhub` | 0.15 (15) | 26 | **34** | own keystore | Shizuku api/provider 13.1.5 |
| Hatch | `com.cjd.spaceextract` | 0.8 (8) | 26 | **34** | **none in build.gradle — verify** | Shizuku 13.1.5 |
| Pack | `com.cjd.ziijhaypack` | 0.8 (8) | 26 | **34** | own keystore | Shizuku 13.1.5 |
| Dupe | `com.cjd.ziijhaydupe` | 0.12 (12) | 26 | **34** | own keystore | Shizuku 13.1.5 |
| Wake | `com.cjd.ziijhaywake` | 0.18 (18) | 26 | **34** | own keystore | none |
| K-Task | `com.cjd.ktaskzj` | 0.9 (9) | 26 | **34** | own keystore | Shizuku 13.1.5 |
| Gx Galaxy | `com.cjd.gxgalaxy` | 0.14 (14) | 26 | **34** | own keystore | Shizuku 13.1.5, ML Kit text-recognition 16.0.1 + translate 17.0.3 |

Notes: storefront/README versions lag the source (Hub 0.14, Hatch/Pack 0.7, K-Task 0.8, Gx 0.13, Dupe 0.11 in the README vs newer source above) — reconcile before any listing. All apps have `allowBackup="true"`. No ads/analytics/crash SDKs anywhere; Gx's ML Kit pulls in Google data-transport components (model downloads/diagnostics) — that must be reflected in Gx's Data safety form.

## Universal checklist (every app)

### Account & process
- [ ] Play Console developer account: one-time US$25, identity verification, physical Android device verification for personal accounts.
- [ ] If the personal account was created after Nov 13, 2023: closed test with **≥12 testers opted in for 14 continuous days** before production access (per app, until the account has production access). Recruit 15–20 real testers; engagement is checked, installs alone may not pass.
- [ ] Developer name, contact email, and (for paid apps — not planned) payments profile. All seven are free with no IAP: declare "no ads, no in-app purchases".
- [ ] Decide account type deliberately: personal vs organization (organization needs a D-U-N-S number; no closed-test requirement).

### Build & signing
- [ ] Raise `compileSdk`/`targetSdk` **34 → 36**; retest edge-to-edge insets, back behavior, FGS start restrictions, exact/full-screen intent rules, photo/media permission behavior on Android 14/15/16.
- [ ] Ship **AAB** (App Bundle), not APK, for Play. Confirm the manual aapt2/javac/d8 pipeline can produce a signed AAB, or add a Gradle bundle build — currently unproven in this workspace.
- [ ] **16 KB page-size support** for 64-bit native code (required for target 35+; Play blocks non-compliant updates from Feb 1, 2027). Check Shizuku/ML Kit native libs; pure-Java apps likely fine, verify per app.
- [ ] Enroll in **Play App Signing**; keep each app's own upload keystore backed up privately (six-app backup already prepared — confirm Hatch's key: its `build.gradle` has **no signingConfig**, so document how release APKs are signed today before enrolling).
- [ ] Remove or flavor-gate `REQUEST_INSTALL_PACKAGES` and the GitHub self-update flow in Play builds (Play updates the app; self-updating outside Play is a policy violation). Keep it only in the GitHub build.
- [ ] Set `allowBackup` deliberately; add backup/data-extraction rules so secrets (Gx AI key) and sensitive state are excluded from cloud backup. Today `allowBackup="true"` with no rules seen — fix before submission.
- [ ] R8/minify decision (currently `minifyEnabled false`), mapping files, and a release-build smoke test on a low-end Android 8–10 phone plus a current phone.

### Store listing assets (per app)
- [ ] App name (≤30 chars), short description (≤80), full description (≤4000) — adapt the storefront README copy; no keyword stuffing, no "best/#1" claims.
- [ ] Icon 512×512 PNG (have mini-mascot icons — export at size), feature graphic 1024×500 (adapt banners), phone screenshots: minimum 2, prepare 4–8 at 1080px+ (have some in `ceejvfx-apps/images/screenshots/` for Hub/Hatch/Pack/K-Task only — Dupe/Wake/Gx need sets).
- [ ] Category + tags (Tools for most; Wake: Travel & local or Tools; Gx: Tools/Personalization — not Games, it is not a game).
- [ ] Privacy policy URL (portfolio `privacy.html` once deployed), support email, optional website.
- [ ] Content rating questionnaire (IARC) — expect Everyone/PEGI 3; answer honestly on user-generated content (Gx AI chat / mini browser may push rating up — declare web access).
- [ ] Target audience & content: 18+ or 13+ declaration (not directed at children), ads declaration = no ads, app access = no login required (declare full access, no credentials needed).
- [ ] Data safety form (per app below), permission declarations with **video demonstrations** where Play asks (accessibility, FGS, all-files, media, full-screen intent, VPN, usage access).
- [ ] Countries/regions, release notes, staged rollout plan.

## Permissions justification & policy risk per app

Risk key: 🔴 likely rejection/declaration fight · 🟠 declaration + justification needed · 🟢 routine.

### CJ Hub — 🔴 do not submit as-is
- `QUERY_ALL_PACKAGES` 🟠 (installed-state checks — justifiable), `REQUEST_INSTALL_PACKAGES` 🔴 + downloading/installing APKs from GitHub = alternative-store/self-update behavior Play prohibits for most apps. Optional silent install via root/Shizuku 🔴.
- Verdict: keep GitHub-only. If ever submitted, it would need to become a catalogue/info app with Play links only — a different product.

### Hatch by CJVFX — 🟠
- `MANAGE_EXTERNAL_STORAGE` (all-files) 🟠: core file-manager/extractor use case is a recognized category, but Play requires a declaration proving SAF/media-store alternatives don't work (extracting arbitrary archives to arbitrary folders + truncating the source ZIP is a strong argument — write it carefully, with video).
- `QUERY_ALL_PACKAGES` 🟠 (game-folder picker), FGS `dataSync` 🟠 declaration, `POST_NOTIFICATIONS` 🟢, `REQUEST_INSTALL_PACKAGES` 🔴 remove in Play build.
- Root/Shizuku game-folder mode 🟠/🔴: privileged shell access is not banned per se, but reviewers may flag circumventing Android storage restrictions. Consider Play flavor without root/Shizuku (SAF only) vs declaration risk.
- Data safety: no data collected/shared by us; update check sends IP/request to GitHub (see Data safety note below).

### Pack by CJVFX — 🟠 (same shape as Hatch)
- `MANAGE_EXTERNAL_STORAGE` 🟠, `QUERY_ALL_PACKAGES` 🟠, FGS `dataSync` 🟠, `REQUEST_INSTALL_PACKAGES` 🔴 remove, root/Shizuku 🟠/🔴.
- Extra: pack files contain other apps' data — listing must not encourage piracy; frame as backup/transfer of the user's own game data.

### Dupe by CJVFX — 🟠, good early candidate
- `READ_MEDIA_IMAGES/VIDEO/AUDIO` + legacy storage 🟠: broad media access needs the Photo & Video permissions declaration; Play pushes the photo picker, which cannot do whole-library duplicate scanning — that is the justification, with video. Expect scrutiny.
- FGS `dataSync` 🟠, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` 🟠 (only if core function breaks without it — justify or drop), `REQUEST_INSTALL_PACKAGES` 🔴 remove, Shizuku/Root permanent-delete mode 🟠 (label clearly; consider gating in Play flavor).
- Data safety: no data collected/shared (hashing on-device).

### Wake by CJVFX — 🟠, best first submission
- `ACCESS_FINE/COARSE_LOCATION` 🟠 with prominent in-app disclosure before the permission prompt. **No `ACCESS_BACKGROUND_LOCATION`** — good; keep it that way (trip runs as location FGS started while in use). FGS `location` type declaration + video 🟠.
- `USE_FULL_SCREEN_INTENT` 🟠/🔴: on Android 14+ this is auto-granted only to calling/alarm apps; Wake is functionally an alarm — declare that use case, handle the "denied" path gracefully (heads-up notification fallback), and test on Android 14/15/16.
- `RECEIVE_BOOT_COMPLETED`, `WAKE_LOCK`, `VIBRATE`, battery-optimization exemption 🟠 (justify: alarm must fire on time), `REQUEST_INSTALL_PACKAGES` 🔴 remove.
- Third parties in listing + Data safety: OSM tiles, Nominatim search text, OSRM coordinates. **Open-Meteo is not in the current code** (checked Dec 12, 2026) — if weather is added later, update privacy policy + Data safety before release.
- Data safety: precise location **collected and shared** (coordinates to OSRM, search text to Nominatim, map area to OSM tile server), not for tracking, not sold; user can use offline mode. Saved places/history on-device only.

### K-Task by CJVFX — 🔴 high risk
- **Accessibility service** (`canRetrieveWindowContent=true`, automates Settings → Force stop) 🔴: Play restricts accessibility to apps serving users with disabilities or a narrow set of approved use cases; automation/tasker-style uses face rejection unless declared and approved. Needs prominent disclosure, consent flow, declaration form + video, and still may be refused.
- `PACKAGE_USAGE_STATS` 🟠 declaration, `QUERY_ALL_PACKAGES` 🟠, FGS `dataSync` 🟠, boot receiver/battery exemption 🟠, `REQUEST_INSTALL_PACKAGES` 🔴 remove, root/Shizuku force-stop 🟠/🔴.
- Realistic Play version: labels + guidance only (deep-link to each app's Settings page for manual Force stop), no accessibility automation, no root/Shizuku. Decide if that product is still worth listing.
- Data safety: installed-app list + usage stats read on-device, not collected/shared (but declare per form guidance since access itself is sensitive).

### Gx Galaxy — 🔴 highest risk, submit last (if at all)
- Accessibility (force-stop automation + input mapping/macro/auto-clicker) 🔴 — same restriction as K-Task, plus macro features risk "cheating" policy flags; in-app ban warnings help users, not Play review.
- `SYSTEM_ALERT_WINDOW` 🟠, notification listener 🟠 (declare; sensitive), `PACKAGE_USAGE_STATS` 🟠, `QUERY_ALL_PACKAGES` 🟠.
- **VPN service** 🟠/🔴: Play VPN policy requires declaration, prominent disclosure, and that VPN use is core functionality; local-only blocking VPN must be explained precisely (no remote server, no traffic collection) — reviewers may still push back.
- FGS `mediaProjection` + `specialUse` 🟠 declarations with video; `RECORD_AUDIO`/`CAMERA` 🟢/🟠 (facecam/recording, runtime prompts + disclosure); `KILL_BACKGROUND_PROCESSES`, Wi-Fi state change 🟢/🟠; `REQUEST_INSTALL_PACKAGES` 🔴 remove; root/Shizuku extras 🟠/🔴.
- **AI Chat with user-supplied key/endpoint** 🟠: declare user-generated content + data sharing with user-chosen provider; content-rating answers must mention AI chat and unrestricted web access (DuckDuckGo mini browser).
- ML Kit 🟠: model downloads from Google; Data safety must cover Google's diagnostics per ML Kit guidance — verify current ML Kit Data safety instructions at submission time.
- Data safety (draft): user messages shared with user-chosen AI provider (user-initiated), search queries to DuckDuckGo (user-initiated), app activity/usage read on-device only, recordings/screenshots on-device only, no data collected by developer, no tracking.
- Also: Gx is explicitly "in development" — finish 1.0 criteria (real-device tier tests, crash-free days) before Play; early-access track is an option.

## Data safety — shared decision needed

Every app's update check (and Hub's downloads) sends the device IP address + request to GitHub. Google's form counts data transmitted off-device, including to third parties, with narrow ephemeral-processing exceptions. **Recommendation:** answer conservatively and consistently across all seven apps (declare the GitHub request honestly rather than claiming "no data shared" while Wake/Gx clearly share), and re-check Google's current Data safety guidance at submission. The privacy policy already discloses this, so policy and form will match.

## Suggested sequence

1. Deploy privacy page (Netlify) → policy URL live. ✅ policy written Dec 12, 2026.
2. API 36 bump + AAB pipeline + backup rules, family-wide; remove install-packages/self-update in a Play flavor.
3. Wake first (declarations: location FGS, full-screen intent), Dupe second (media declaration).
4. Hatch/Pack (all-files declaration; decide root/Shizuku in Play flavor).
5. K-Task/Gx only after a deliberate Play-flavor decision on accessibility/VPN/root; Hub stays GitHub-only.
6. Closed test (12 testers / 14 days) once the first app is listing-ready; reuse learnings per app.

## Sources

- Google Play target API requirement (API 36 for new apps/updates from Aug 31, 2026): https://developer.android.com/google/play/requirements/target-sdk and https://support.google.com/googleplay/android-developer/answer/11926878?hl=en-GB
- App manifests/build files in `~/workspace` (ziijhayhub, spaceextract, ziijhaypack, ziijhaydupe, ziijhaywake, ktaskzj, gxgalaxy), read Dec 12, 2026.
- Privacy policy: `PRIVACY.md` in this repo; portfolio `privacy.html`.
