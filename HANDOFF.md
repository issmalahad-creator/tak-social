# HANDOFF.md — start here (tak-social pages)

Written 2026-12-29 for any new Claude session, on the Lenovo PC or in the cloud.

## 1. What it is

A small static site served by GitHub Pages at `https://issmalahad-creator.github.io/tak-social/`
(public repo `issmalahad-creator/tak-social`, branch `main`). It has two jobs:

| File | What |
|---|---|
| `index.html`, `android/`, `windows/` | Download page for the **Talib Al-Ilm** apps (Android and Windows). Main links are the lite builds; full builds are second links. The files themselves are GitHub Releases of `TalibAlIlmApp` (tag `app-v1.0.0`) |
| `version.json` | The Talib app's update check reads this once a day. Raise `version` only after the new release files are published |
| `privacy.html`, `terms.html` | Privacy policy and terms for **TAK Social**, Ismail's TikTok developer app (Sandbox). Talib and Peak Jobs both use it to put videos in TikTok drafts |

## 2. Where things live

- PC: the Lenovo **DESKTOP-BHF79SN** (never DESKTOP-TBEQ9KU). The Talib PC session made the
  download page; clone this repo next to the Talib checkout if it isn't there.
- TikTok app keys and account tokens are **not** here: they live only on the Lenovo under
  `G:\Automation\secrets\` and must never be committed.

## 3. How it ships

A push to `main` updates the public page within a few minutes. To announce a Talib release:
publish the APK/zip files on the TalibAlIlmApp Releases page first, then change `version`
here (it must match `kAppVersion` and `pubspec.yaml` in the app). Ismail has a standing yes
for Talib releases when checks pass; ask him before changing the privacy policy or terms.

## 4. Where it stands (2026-12-29)

- `main` = `27581a7` (2026-12-26): download page with the full offline phone version.
- `version.json` says `1.0.0`.

## 5. Rules

- Keep it small and static; no tracking scripts.
- The download page belongs to Talib Al-Ilm; Peak Jobs only shares the TikTok app. Don't put
  either project's code here.
- Keep messages to other sessions short so they use few tokens.
