# Settings port status

Upstream master `108c8de43` (2026-12-10). Baseline `5c7a35dd4` (2026-10-03).

## Maintainer's existing work

The maintainer has already built a programmatic Settings UI. It is a separate window, not a
port of `PreferencePanel.xib`.

- `3b35b1b3` (2026-12-08) adds the window, the design document `docs/settings-rewrite.md`
  and `sources/Settings/{Framework,Pages,Legacy,Window}/`. It sits behind the
  `useNewSettingsWindow` advanced setting, which is on by default in betas.
- Upstream branch `settings-rewrite` (`27206adf`) is that work before it was squashed:
  `0355a2ea` to `27206adf`, 14 commits, all from 2026-12-08. Nothing on it is newer than
  master.
- Work item 13038 on GitLab (2026-09-11, “Updating Settings design”) is a proposal to
  redesign the window. Its API shows no related merge requests. Its notes need sign-in, so
  they were not read.

### His conventions

| Topic | Convention | Where |
|---|---|---|
| Language | Swift; new Objective-C only for minimal call sites | `docs/settings-rewrite.md` “Process decisions” |
| Toolkit | AppKit in code; no SwiftUI except leaves inside `NSHostingView` | same, “Toolkit” |
| Page model | `SettingsPage` types whose `define()` returns a `SettingsNode` tree, drawn by `SettingsFormRenderer` | `sources/Settings/Framework/SettingsNode.swift`, `SettingsPage.swift`, `sources/Settings/Window/SettingsFormRenderer.swift` |
| Page location | `sources/Settings/Pages/<Area><Page>Page.swift`, listed in `SettingsPageCatalog.swift` and `Window/SettingsNavigation.swift` | `sources/Settings/Pages/` |
| Classic window | XIB stays frozen; outlets never move; `iTermSettingsLegacyPageHost` claims XIB controls by ivar name (`.xib("name")`) and runs `defineControl:` | `sources/Settings/Legacy/SettingsLegacyPageHost.swift:245`; doc “Quarantine and end state” |
| End state | XIBs, `Legacy/` and the classic window are deleted, not ported | doc, rollout step 7 |
| Strings | `xcstrings/Localizable.xcstrings`, keys `Settings.<Area>.<Name>`, with `.ToolTip` and item suffixes (e.g. `Settings.Pointer.QuickLookHoverMode.Off`) | `sources/Settings/Pages/PointerGeneralPage.swift:12-123` |
| Translations | `tools/copy_settings_translations.py` copies translations from the XIB catalogs where the English is identical; `--dry-run`, `--prefix`, `--prefer`; the XIB catalog is left as is | `tools/copy_settings_translations.py:1-25` |
| Harness | Structure and state snapshots per pane, from the XIB build | `ModernTests/Resources/SettingsSnapshots/`, `ModernTests/Resources/SettingsStateSnapshots/`, `ModernTests/SettingsSnapshotTests.swift`, `ModernTests/SettingsLegacyPageTests.swift` |

### Status by pane

Every place in the new window's navigation has a code-built page
(`sources/Settings/Window/SettingsNavigation.swift:14-78`); none is a classic-only
placeholder. Only three of those pages also drive their classic pane through the Legacy host.
The rest are new-window only “by the user's choice”
(`docs/settings-rewrite.md:1003`; `SettingsPageCatalog.newWindowOnly`).

| Classic pane | New window | Classic pane driven by the page |
|---|---|---|
| Pointer › General | `PointerGeneralPage` | yes, `PointerPreferencesViewController.m:48-52` |
| Appearance › Panes | `AppearancePanesPage` | yes, `AppearancePreferencesViewController.m:136` |
| Profiles › Web | `ProfilesWebPage` | yes, `ProfilesWebPreferencesViewController.swift:26` |
| Pointer › Bindings | `PointerBindingsPage` (hosts the classic editor) | no; the editor moved to `PointerBindingsEditor.xib` |
| General (all sub-tabs), AI | `GeneralPages.swift`, `GeneralPerformanceAndIntegrationsPages.swift`, `AIPages.swift` | no |
| Appearance (other tabs) | `AppearancePages.swift` | no |
| Profiles (all other tabs) | `Profiles*Page.swift` | no |
| Keys | `KeysPages.swift`, `KeysHotkeyPage.swift`, `KeyBindingsPages.swift` | no |
| Arrangements, Shortcuts, Advanced | `ArrangementsPage`, `WorkgroupsPage`, `ActionsPage`, `SnippetsPage`, `AdvancedPage` | no |

No pane is untouched in the new window. No pane of the classic window is built in code; his
plan never builds one.

### Pointer and Profiles › Web as a first xib port

Both are already done in his scheme. On Pointer's nib wiring:

- `PointerPreferencesViewController` has 11 outlets plus `_tabView` and `view`
  (`PreferencePanel.xib` object `pwh-OY-l3e`), and one `IBAction` forwarder
  (`PointerPreferencesViewController.m:54-56`). Its `awakeFromNib` only binds the page
  (`:48-52`).
- `PointerPrefsController` (xib object `6117`, line 76) has one outlet in
  `PreferencePanel.xib`, `_bindingsContainer` (line 78), and nothing in that xib targets
  it. Its other 23 outlets and 8 actions (`PointerPrefsController.m:139-168`,
  `PointerPrefsController.h:92-99`) live in `PointerBindingsEditor.xib`. Its `awakeFromNib`
  loads that second nib into the container (`PointerPrefsController.m:679-702`).
  `PreferencePanel.m:90` imports it but holds no reference.
- A code port of Pointer's subtree must therefore recreate `_bindingsContainer` and the
  `awakeFromNib` path, while `PointerBindingsEditor.xib` stays a nib.

## Measurements against the ADR

| Measure | ADR | Baseline `5c7a35dd4` | Now | Delta from baseline |
|---|---:|---:|---:|---:|
| Pointer subtree (`qwf-ly-A8K`), xib lines | 254 | 254 | 212 | −42 |
| buttons | 11 | 11 | 10 | −1 |
| pop-up buttons | – | 0 | 1 (3 items) | +1 |
| text fields | 3 | 3 (2 editable) | 4 (0 editable) | +1 |
| tables | 1 | 1 | 0 | −1 (moved to `PointerBindingsEditor.xib`) |
| inner tabs | 2 | 2 | 2 | 0 |
| `PreferencePanel.xcstrings` string units | ~6,600 | 6,633 | 45,384 | +38,751 |
| keys | – | 1,113 | 1,058 | −55 |
| languages | – | 6 | 43 | +37 (36 translation commits, 2026-10-31 to 2026-11-13) |
| units by state | – | 5,510 translated, 1,113 new, 10 needs_review | 44,320 translated, 1,058 new, 6 needs_review | |

The units are counted as `stringUnit` objects in the catalog JSON; there are no plural
variations in it.

## xib counts: `sources/Settings/Base.lproj/PreferencePanel.xib`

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
