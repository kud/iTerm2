# PreferencePanel.xib status

Upstream master: `108c8de43` (2026-12-10). Baseline: `5c7a35dd4` (2026-10-03).

## Counts in `sources/Settings/Base.lproj/PreferencePanel.xib`

| Measure | Baseline (recorded) | Baseline (recounted) | Now | Delta vs recount |
|---|---:|---:|---:|---:|
| Lines | 11,310 | 11384 | 10421 | -963 |
| `fixedFrame="YES"` | 876 | 883 | 829 | -54 |
| `nextKeyView` outlets | 136 | 136 | 138 | +2 |
| `<menuItem>` | 374 | 374 | 351 | -23 |
| `sendsActionOnEndEditing="YES"` | 218 | 218 | 205 | -13 |
| `continuous="YES"` | 31 | 31 | 33 | +2 |
| `toolTip=` | 35 | 35 | 35 | +0 |
| `<accessibility>` | 35 | 35 | 31 | -4 |
| `<userDefinedRuntimeAttribute>` | 15 | 15 | 15 | +0 |
| `<binding>` | 2 | 2 | 0 | -2 |
| `customClass=` | 262 | 262 | 253 | -9 |

Each figure is a `grep -c` of the pattern shown. Recounted with the same patterns at
`5c7a35dd4`, two baseline figures differ from the recorded ones (lines 11,384 vs 11,310;
`fixedFrame` 883 vs 876), so the earlier reading probably used other patterns or another
revision. Deltas are given against the recount.

## Upstream direction since the baseline

`3b35b1b3` (2026-12-08, “Add a new Settings window built in code”) adds
`docs/settings-rewrite.md`, `sources/Settings/{Framework,Pages,Legacy}/` and a code-built
Settings window behind the `useNewSettingsWindow` advanced setting (default in betas).
Relevant points from that document:

- Pages are Swift `SettingsNode` trees drawn by a shared form renderer; AppKit in code.
- XIBs stay frozen: in the classic window a Legacy adapter claims existing XIB controls
  through `.xib("outlet")`; IBOutlets never move; the XIBs are deleted with the old window.
- Pointer is already converted (`sources/Settings/Pages/PointerGeneralPage.swift`);
  `PointerPreferencesViewController.m` is reduced to outlets, `awakeFromNib` and a forwarder.
- Strings go to `xcstrings/Localizable.xcstrings` under `Settings.<Pane>.<Name>` keys;
  `tools/copy_settings_translations.py` copies translations from the XIB catalogs.
- Golden snapshots of every pane live in `ModernTests/Resources/SettingsSnapshots/` and
  `SettingsStateSnapshots/`.

## Commits touching the xib since the baseline

- `3b35b1b3` 2026-12-08 Add a new Settings window built in code
- `e06eb422` 2026-11-25 Add HDR text for the focused pane
- `d3ef1b0a` 2026-11-19 Web Quick Look on the browser engine, plus Quick Look on hover
- `74c61cc1` 2026-11-12 Fix layout of profile key bindings settings view
- `51aecbf6` 2026-11-12 Add a Control-Tab switcher for Cycle Tabs
- `ea23bff0` 2026-11-11 Support smooth-typing animation with the block cursor
- `a1f6ce9d` 2026-11-06 Combine script permissions into one tabbed Manage Permissions sheet
- `45d87ea7` 2026-11-05 Fix the tooltip on the right-to-left scripts setting
- `574e1ab8` 2026-10-29 Limit how many sessions execute tokens at once
- `7374bd37` 2026-10-26 Align and localize the API access over ssh button and its sheet
- `814de935` 2026-10-25 Run it2 over SSH Integration
- `8b6706f0` 2026-10-24 Keep the Hotkey settings labels clear of their controls
- `4fa93c7d` 2026-10-24 Fit the Smart Selection sheet's translated labels
- `a953a86c` 2026-10-14 Fix typos and localization gaps in several user-visible strings
- `fe14e534` 2026-10-14 Give the AI key hint room for its longest translation
- `0f4c69c5` 2026-10-14 Wire the Prevent Sleep checkbox to settingChanged:
- `b134abde` 2026-10-12 Add nushell shell integration (#795)
- `2c11be0d` 2026-10-12 Add Python API to run JavaScript in browser sessions
- `bc36feb8` 2026-10-11 Rework Focus Follows Mouse so it stops taking focus from fields in a pane
- `e798b229` 2026-10-09 Let each profile choose the sound its bell makes
- `9bbe6a97` 2026-10-07 Move the menu bar item to Settings and show a bug on evaluation errors
- `18893448` 2026-10-05 Fix frame of views in settings>general>ai>prompts

## Commits touching `sources/Settings` since the baseline

239 commits (211 files, +342,943/−29,096 lines, most of it from `3b35b1b3`). Reproduce with:

    git log --format='%h %cs %s' 5c7a35dd4..108c8de43 -- sources/Settings
