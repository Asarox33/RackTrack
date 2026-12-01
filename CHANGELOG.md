# Changelog

User-facing notes for GitHub Releases (notes only — no APK attached). When bumping
`racktrack.versionName`, add a `## X.Y.Z` section **before** merging to `main`.
CI (`cut-release.yml` / `release.yml`) copies that section into the GitHub Release body.

Format: [Keep a Changelog](https://keepachangelog.com/)-style headings under each version.

## 2.0.0 — 2026-12-01

### Features

- **Design System v1** — one visual world with three themes: Blue glossy, Warm light, Dark
  teal (filigree + board HUD stat strip).
- **Brand** — stylized R + RackTrack wordmark; Play icon, feature graphic, remove-ads IAP
  art; in-app launcher mipmaps + cold-start splash (Blue glossy).
- **KMP shared module** — pure domain lives in `:shared` (android + jvm); Compose UI stays
  on Android.
- **i18n** — UI / summary / PDF / prose dialogs in **en** (default) + **fr / de / es / it /
  nl / pt**; unknown system locales fall back to English. Settings **Language** swipe
  picker (Twemoji flags + endonyms; System follows the device). Board action chips stay
  English abbreviations.
- **About** — dedicated screen from Setup info control (not during live match); credits
  fonts (SIL OFL) and Twemoji flags (CC BY 4.0).
- **Multi-ruleset packs** — Settings choose **FFB** (default) / WPA / APA / BCA·CSI /
  **Matchroom (9)**. Scoreboard deltas only (APA: no push-out / no 3-foul rack loss + **8OB**;
  BCA/CSI 14/1: illegal open −2 only). Matchroom applies to **9-ball only**; other modes
  stamp FFB. Official-rules link follows the selected pack.
- **Per-mode match defaults** — Settings list rows (iOS/Android style): **8-Ball /
  9-Ball / 10-Ball / 14/1** with current summary, tap to edit that mode only (race +
  break, or distance + innings). Shipped race lengths **5 / 7 / 7**. Setup applies the
  selected mode’s defaults; legacy single race / break prefs migrate until edited.
  Remove-ads + Restore sit on one row.

### Fixes

- **Opening breaker seat** — the player who breaks first is always shown top (portrait) or
  left (landscape), regardless of name order on setup.
- **New match confirm** — leaving an in-progress match or training asks for confirmation so
  a mis-tap does not discard the live board.

### Notes

- Play candidate (owner 2026-12-01): ship **2.0.0** to Internal / Closed without waiting for
  1.2 Production. Closed **12×14** still required before Production. `versionCode` **200000**.

## 1.2.3 — 2026-09-09

### Fixes

- **Opening breaker seat** — the player who breaks first is always shown top (portrait) or
  left (landscape), regardless of name order on setup.
- **New match confirm** — leaving an in-progress match or training asks for confirmation so
  a mis-tap does not discard the live board.

## 1.2.2 — 2026-08-21

### Improvements

- **14/1 innings table** (match summary + PDF) — two-row header with player names, then
  `# | End | Pts | Tot | Tot | Pts | End` so cumulative scores sit in the center. Solo
  training uses `# | End | Pts | Tot`.

## 1.2.1 — 2026-08-19

### Features

- **Adaptive live boards** — race and 14/1 scale from available pane size on phones, folds,
  and tablets (readable scores / actions without S25- or tablet-only hacks). Sizes use a
  touch **floor** and a tablet **ceiling** so chrome does not explode on large screens.
- **Race to / 14.1 format** — setup (and Settings defaults) use **inline swipe** pickers for
  race length, distance, and innings (including **∞** on the innings strip) — no extra modal.
  Same swipe strip for 14/1 balls-left on the visit-end modal.
- **Settings page** — Settings is a full screen (like History), not a modal sheet; Back
  returns to Setup or the live match.
- **14/1 illegal opening break** — after **BREAK −2**, opponent chooses **ACCEPT** (take the
  table) or **RE-BREAK** (same breaker; further illegal opens stack another −2).
- **9/10 push-out** — FFB decision tree on the scoreboard: **PUSH OUT** → CLEAN / FOUL →
  **TAKE** / **GIVE BACK**. A dry break does not remove the push-out window. End-of-match
  summary / PDF / history show **Push outs** (announcements) next to Dry / Golden.

### Bug fixes

- **Tall phones** — run-out and consecutive-foul chips stay visible under the score (reserved
  height + muted-icon contrast).
- **Cold start (Play release)** — R8 + WorkManager auto-init could kill the process before UI
  (`InitializationProvider` / `WorkDatabase`). Keep rules + disable WM/Ads providers at
  process start; defer monetization until after the first Compose frame.

### Notes

- Closed / Internal rebuilds of this name use `versionCode` `102010`+ (see `docs/07`).
  Play used through **102014**; **102015** = CI Play Internal smoke (same 1.2.1 notes).

## 1.2.0 — 2026-08-17

### Features

- **AdMob interstitial** — optional full-screen ad when starting a match or solo training
  (not during live scoring). At most one shown every 5 minutes; never blocks start if the ad
  is missing, fails, or is still loading.
- **Remove ads (IAP)** — one-time Play purchase `remove_ads` (~4,99 €) plus Settings
  **Remove ads** / **Restore purchases**.
- **UMP consent** — Google User Messaging Platform before ad requests where required (e.g. EEA).

### Notes

- First Play production candidate for strangers must ship with this monetization stack
  (see `docs/09-monetization.md`). Internal testing may use Google/sample or real AdMob units.

## 1.1.1 — 2026-08-15

### Improvements

- **Font licenses (OFL)** — ship SIL Open Font License texts for **Bebas Neue** and **Outfit**
  in the APK (`assets/licenses/`) and credit them in Settings → About (required for embedding
  OFL fonts in a distributable / monetized app).

## 1.1.0 — 2026-08-14

### Features

- **14/1 solo training** — on setup, toggle Solo for practice without an opponent (one name,
  one score column). Same points / PASS / FOUL / BREAK −2 / On Table. Summary, history, and PDF
  use a single innings column titled like `Alex — solo` (same HR / avg / Inn / fouls stats).
- **Save PDF** — summary modal has SHARE and SAVE; SAVE opens the system file picker
  (Downloads or any folder) without needing a share target app.
- **Golden felt** — new warm mustard-gold cloth tone in settings.

### Improvements

- **PDF header / footer** — Started / Ended / Duration sit on the right of the header; every
  page footer shows `Generated by RackTrack {version} (build {code})` plus page number.
- **14/1 innings labels** — clearer match header (`inn 29–30/30`) and per-seat `Inn 29/30`.

## 1.0.2 — 2026-08-13

### Features

- **Scroll hints on modals** — when summary, settings, or 14/1 visit-end content overflows,
  a bottom fade + ▼ chevron appears until you reach the end (so scroll is discoverable).

### Bug fixes

- **14/1 PDF innings table** — vertical column separators after the inning `#` and after
  player 1 (pts + end), so the two sides read more clearly.

## 1.0.1 — 2026-08-12

### Features

- **Club match pause** — pause/resume control next to Settings on the board. Stops match and
  rack duration accounting for a break (toilet / smoke / drink). No max length; pause time is
  not shown in stats or the PDF (not an FFB player timeout, not a shot clock).
- **14/1 innings table (summary + PDF)** — one paired table: inning `#`, player 1 points + end,
  player 2 points + end (readable score sheet instead of two separate columns).
- **Foul clear affordance (9/10)** — when consecutive fouls can be reset after a legal shot, the
  foul chip shows a border and **TAP TO CLEAR**.

### Bug fixes

- **14/1 visit-end modal** — when balls left is raised above On Table, the warning no longer
  pushes CANCEL/CONFIRM off-screen (height cap + scrollable body; landscape and portrait).
- **Golden / Dry after foul clear (9/10)** — clearing the consecutive-foul counter no longer
  re-enables Golden, Dry, or break-and-run for the same rack. Match foul totals still count
  every `FOUL` event.
- **8-ball** — consecutive-foul clear remains unavailable; Dry stays disabled after a foul in
  the rack.

## 1.0.0 — 2026-08-10

### Features

- First table-ready release: 8/9/10 race boards + 14/1 continuous, settings, local history,
  styled PDF share, alternate/winner break, 14/1 visit-end modal and On Table tracking.
- Semver + automatic GitHub Release APK after green CI on `main`.
