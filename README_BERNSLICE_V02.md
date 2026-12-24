# BernSlice v0.2.0 — purple guy update

What changed:
- Title screen: the FRIDAY NIGHT FUNKIN logo is replaced by the purple guy
  (left side, with a beat-bump pulse). GF and "Press Enter" unchanged.
- Main menu: menu items are now a vertical list on the LEFT, purple guy
  BIG on the right, purple-tinted background. Achievements/Options sit
  under the left menu. Version text now says BernSlice v0.2.0.

## Upload these files to your fork (molqieavi/Psych-Engine-1.0.4-Mobile)

Same-name uploads replace the old file. Open each folder on GitHub first,
then Add file -> Upload files -> Commit changes.

1. Repo root folder:
   - Project.xml
   - README_BERNSLICE_V02.md
2. source/states folder:
   - TitleState.hx
   - MainMenuState.hx
3. assets/shared/images folder:
   - bernslicePurpleGuy.png  (NEW file)

## Build and install

1. Actions -> Main Build -> Run workflow. Let it run (about 25 minutes,
   like run #8). Do not cancel.
2. When Build Android is green, open the run, download the
   BernSlice-Android artifact, extract the zip.
3. Install the APK over v0.1 — same package and signing, so it updates
   in place and keeps your mods/settings.

Success sign: title screen shows the purple guy instead of the FNF logo;
main menu items on the left, purple guy big on the right, and
"BernSlice v0.2.0" at the bottom left.
