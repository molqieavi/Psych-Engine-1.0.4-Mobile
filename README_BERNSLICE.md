# BernSlice

BernSlice is Bernardo's own mobile Friday Night Funkin' engine, based on the
Psych Engine 1.0.4 mobile port. Psych mods, Lua scripts, and the chart editor
come with the base; BernSlice's own features get added on top, one at a time.

- Base: https://github.com/funkinportingmobile/psych-engine-1.0.4-mobile
- Base commit: 01335eb4bab96d5ab0a8fb1eb89dd35d57ca2352 (2026-10-22, "hello")
- BernSlice version: 0.1.0 (branding milestone; not yet compiled or tested
  on a phone — the first cloud build is the test)

All original credits stay: Psych Engine by ShadowMario, Friday Night Funkin'
by ninjamuffin99 / The Funkin' Crew, and the mobile porters (Funkin' Porting
Mobile Team). "BernSlice by Bernardo" is added alongside them, never replacing
them. License files and notices in the base repo must be kept as-is.

## Status of v0.1 — branding applied

Done in the source tree:
- Project.xml: title "BernSlice", file "BernSlice",
  packageName/package "com.bernardo.bernslice", version "0.1.0",
  company "Bernardo". The different package name means BernSlice installs
  **alongside** Psych Engine instead of replacing it.
- BernSlice app icons in art/icons/ (iconOG.png 512px, plus 64/32/16px):
  bold white "B" with a cyan slice slash on purple.
- Credits screen: new "BernSlice / Bernardo" section at the top; every
  original credit below it is untouched.
- Main menu version text: "BernSlice v0.1.0 (Psych Engine v1.0.4)".
- Cloud build fixed for a fresh fork (see below).
- Discord RPC is desktop-only in BernSlice: the Android hxdiscord_rpc fork
  lives in a private repository that a fresh fork cannot fetch, so mobile
  builds no longer depend on it. Desktop builds still get Discord RPC from
  the public haxelib release.

## Signing — read before public release

Project.xml's Android certificate still points at the **base repo's**
key.keystore, so v0.1 test APKs are signed with the base project's key.
That is fine for testing on Bernardo's own phone, but before any public
release BernSlice needs its **own** signing keystore:

- Generate it privately (never commit the keystore file or its passwords
  to GitHub; store them as GitHub Actions secrets and inject them at
  build time).
- Back it up somewhere safe. Losing it means future BernSlice updates
  cannot install over old versions.
- Switching keys later forces every user to uninstall/reinstall once,
  so do it before sharing BernSlice publicly, not after.

## Build requirements (from this fork itself)

From .github/workflows/mainBuild.yml (the fork's own Android CI job):
- Haxe 4.3.7
- JDK 17
- Android SDK / NDK: whatever the ubuntu-24.04 GitHub runner provides
  (the workflow uses the runner's ANDROID_HOME and ANDROID_NDK_LATEST_HOME;
  versions are not pinned in the repo)
- Project.xml: Android target SDK 34, minimum SDK 24
- Libraries are installed by setup/mobile.sh, then a pinned FunkinCrew
  hxcpp is installed and rebuilt.
- Android build command: `haxelib run lime build android -release`
- APK output: `export/release/android/bin/app/build/outputs/apk/release/*.apk`
- Workflow artifact name: **BernSlice-Android**

docs/BUILDING.md in the repo only covers desktop builds; the workflow above
is the authoritative Android recipe for this fork.

### Cloud-build fixes already applied

- Removed the "Authenticate Git for Private Repositories" steps from every
  job in .github/workflows/mainBuild.yml — they needed an ORG_PAT_TOKEN
  secret that only exists in the base org, not in Bernardo's fork.
- setup/mobile.sh now fetches hxdiscord_rpc over HTTPS instead of SSH, and
  treats failure as non-fatal (it is a private repo, and BernSlice mobile
  builds don't need it — see Discord note above).
- Artifact names renamed PsychEngine-* → BernSlice-*; the iOS job's app
  paths updated for the new "BernSlice" file name.

## Get the APK — exact steps on your phone (no PC needed)

1. Open the base repo on GitHub:
   https://github.com/funkinportingmobile/psych-engine-1.0.4-mobile
   Tap **Fork**, name your copy **BernSlice**, and create it. (You need a
   free GitHub account; never share your password or tokens with anyone.)
2. Download `BernSlice-v0.1-changes.zip` and extract it. It contains the
   10 changed/added files, in folders matching the repo layout.
3. In your BernSlice fork, replace/add each file in its matching folder.
   For each one: open the folder in the fork → **Add file → Upload files**
   → pick the file from the extracted zip → commit. The files are:

   | File in zip | Folder in your fork |
   |---|---|
   | Project.xml | (root) |
   | README_BERNSLICE.md | (root) |
   | .github/workflows/mainBuild.yml | .github/workflows |
   | setup/mobile.sh | setup |
   | source/states/CreditsState.hx | source/states |
   | source/states/MainMenuState.hx | source/states |
   | art/icons/icon16.png | art/icons |
   | art/icons/icon32.png | art/icons |
   | art/icons/icon64.png | art/icons |
   | art/icons/iconOG.png | art/icons |

   Tip for the hidden .github folder: open
   `github.com/YOUR-USERNAME/BernSlice/tree/main/.github/workflows`
   directly in the browser address bar.
4. Open the **Actions** tab in your fork. If GitHub asks, enable workflows.
   Choose **Main Build** → **Run workflow** → Run.
5. Wait for the **Build Android** job (this compiles the whole engine, so
   it takes a while). The other jobs (iOS/Linux/Windows/Mac) also run;
   only Build Android matters for your phone — if another job goes red,
   ignore it for now.
6. When Build Android finishes green, open that run, download the
   **BernSlice-Android** artifact, unzip it, and install the APK on your
   POCO X7 Pro. Android may ask permission to install from your browser/
   file manager — allow it for this install.
7. **Success sign:** BernSlice installs next to Psych Engine (it does not
   replace it), shows the purple B icon, opens to the title screen, the
   main menu says "BernSlice v0.1.0", and Credits shows Bernardo at the
   top with all original credits below.
8. If the workflow fails: screenshot the run page showing **which step
   name went red** (e.g. "Install Libraries" or "Compile") and send it —
   that step name is what decides the fix. If the APK installs but the
   game misbehaves, screenshot exactly where (title, menu, song start).

## Roadmap

1. Smart mod importer: detect and fix nested mod folders on import, so mods
   never show as "?" with no description.
2. Anti-black-screen mode: automatically downscale oversized sprite sheets
   for Android GPUs, doubling display scale to keep in-game size.
3. V-Slice chart conversion: import V-Slice (Polymod) songs/charts into
   BernSlice's Psych format.
4. Movable/resizable touch hitboxes with saved layouts.
5. Low-end mode: reduced effects/texture budget for weaker phones.
6. Own signing keystore via GitHub secrets before public release.
