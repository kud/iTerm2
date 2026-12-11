# New Settings window: gap analysis

Measured against upstream master `108c8de43` (2026-12-10). Paths are relative to
`sources/Settings/` unless they start with `docs/` or `ModernTests/`. Nothing here was built
or run; every finding comes from reading the code.

Tags: **OS**, stock AppKit behaviour that Apple's own apps follow; **SS**, the System Settings
look; **PLUS**, beyond what the OS does.
Status values: **meets**, **partial**, **misses**.

## Target design

1. **Shell (OS).** The window is an `NSSplitViewController` with a sidebar split item: a
   source-list `NSOutlineView` of categories, with template SF Symbols. The window is
   resizable (minimum about 760×520, default about 900×640) and autosaves its frame. Panes
   scroll instead of resizing the window. Search sits in the toolbar as an
   `NSSearchToolbarItem` and takes ⌘F. An optional navigational back/forward item answers
   ⌘[ and ⌘].
2. **Category list (OS structure).** General's sub-tabs become sidebar items, so there is no
   second level of tabs. The “Magic” grouping is dissolved.
3. **Profiles (OS).** Profile sections are outline children of Profiles. The profile list is
   a middle content column with its own filter. The window title reads “Profile · Section”.
   Edit Session reuses this layout with the profile column hidden.
4. **Form layout (OS).** Each pane uses titled groups: a 13 pt semibold title and an 11 pt
   secondary footer, in place of colon labels. The content column is capped near 640 pt and
   centred, except table-like panes, which fill the width. Dependent rows are indented 20 pt
   and disabled, never hidden. Descriptions come from existing help text and tooltips.
5. **Grouped cards (SS).** Groups are drawn as custom `NSBox` cards: radius 10 (12 on
   macOS 26), `quaternarySystemFillColor`, no stroke. Each setting is one row view holding an
   optional icon, a title, an optional wrapping description and one trailing control.
   Booleans become trailing small `NSSwitch` controls. Sheets open from chevron link rows.
   This step changes styling only; the structure comes from step 4.
6. **Tiles (SS).** Sidebar icons sit on tinted rounded tiles.
7. **Extras (PLUS).** An identity row for Software Update. Search that filters the sidebar.
   A “Modified only” filter and per-row reset in Advanced.
8. **Cross-cutting.** Advanced stays one table with sticky group rows. Every control has an
   accessibility label and help. Only semantic colours are used.

## Gap table

| # | Point | Tag | Today (file:line) | Status | Smallest contribution |
|---|---|---|---|---|---|
| 1a | Split view, sidebar item, source-list outline | OS | `NSSplitViewController` with `NSSplitViewItem(sidebarWithViewController:)` (`Window/SettingsWindowController.swift:169-178`); `outlineView.style = .sourceList` (`:1183`) | meets | – |
| 1b | Template SF Symbols in the sidebar | OS | SF Symbol per place (`Window/SettingsNavigation.swift:14-78`), drawn in an `NSImageView` (`Window/SettingsWindowController.swift:1912-1921`) | meets | – |
| 1c | Sidebar width | OS | Fixed: `minimumThickness == maximumThickness` and `canCollapse = false` (`:171-173`); measured from the longest title (`:59-77`) | partial | Let the sidebar be dragged between the measured width and a maximum, and keep `canCollapse = false`. One change in `init`, plus a `SettingsWindowTests` case. |
| 1d | Window size | OS | Content width is at least 715 pt beside a 220 pt or wider sidebar (`:38-51`). The default height is 740 pt (`:82`) and the least is 300 pt (`:2481`). That makes the window about 935 pt wide at minimum and as its default | partial | Lower `pageWidth` and `profilePageWidth` so that the window's least width is about 760 pt. This needs the renderer's stretch and wrap rules checked at that width, with the width test run in all locales (rollout step 5). |
| 1e | Frame autosave | OS | `setFrameAutosaveName(kind.frameName)` (`:185-193`) | meets | – |
| 1f | Panes scroll, no snap-resize | OS | Pages sit in a scroll view (`Window/SettingsPageViewController.swift:170-182`). But a page's `requiredHeight` raises `contentMinSize` and grows the window (`Window/SettingsWindowController.swift:2545-2580`) | partial | Keep scrolling for every page, and use `requiredHeight` only for filling pages (lists). The window would no longer grow on page change. |
| 1g | Search in the toolbar, ⌘F | OS | An `NSSearchField` sits at the top of the sidebar (`:1002`, `:1209-1250`). ⌘F focuses it through `performFindPanelAction` (`:692-698`) | partial | Host the same field in an `NSSearchToolbarItem`, placed after the sidebar tracking separator. `PagesSettingsSearch` and the results list stay as they are. |
| 1h | Back/forward, ⌘[ ⌘] | OS | A navigational `NSToolbarItem` holding a two-segment control (`:455-497`, `:778-797`), with ⌘[ and ⌘] in `handleKeyEquivalent` (`:509-527`) | meets | – |
| 2a | General's sub-tabs as list items | OS | General is a category with 8 child pages (`Window/SettingsNavigation.swift:14-24`). Clipboard is already top level (`:65`), and so is one other former General sub-tab, with its three pages (`:72`) | partial | Move Startup, Closing, Performance, Scripting, tmux, Software Update and Settings (sync and backup) to the top level in `SettingsNavigation.tree`. Update the path and router tests (`ModernTests/SettingsPathTests.swift`, `SettingsRouterRevealTests.swift`). Page identifiers stay, so stored selections and links survive. |
| 2b | “Magic” dissolved | OS | The new window has no Magic page: its settings already sit on Performance, Scripting and others (`Pages/GeneralPerformanceAndIntegrationsPages.swift:14`, `:174`) | meets | – |
| 3a | Profile sections as outline children | OS | 19 profile pages in 5 sidebar groups under Profiles (`Window/SettingsNavigation.swift:32-53`), finer than the 9 classic tabs | meets (finer) | – |
| 3b | Profile list as a middle column with a filter | OS | `SettingsProfileListViewController` beside profile pages (`Window/SettingsProfileList.swift`), with its own search field aligned with the sidebar's (`Window/SettingsWindowController.swift:195-199`) | meets | – |
| 3c | Title “Profile · Section” | OS | The title is “Settings”; the subtitle is the path, “Profiles › Default › General” (`:609-637`) | partial | A presentation choice, so propose it rather than change it. One change in `titlePath`, plus its existing tests. |
| 3d | Edit Session reuses the layout without the profile column | OS | `showsProfileList: kind == .settings` (`:126-127`); `editSessionTree` (`Window/SettingsNavigation.swift:83-100`) | meets | – |
| 4a | Titled groups, 13 pt semibold, no colon labels | OS | The group header is `systemFont(ofSize: systemFontSize, weight: .semibold)` (`Window/SettingsFormRenderer.swift:1916`); labels lose their colons (`:12-13`) | meets | – |
| 4b | 11 pt secondary footer | OS | No footers. Help is a “?” button beside the group or row (`:779-784`, `:889`), and tooltips come from `.toolTip` | misses | Add a renderer footer for groups and rows, drawn from the node's existing `.help` text when the text is short. Rows keep the “?” for long help. New renderer case with a `SettingsWindowTests` check; no new strings. |
| 4c | Content capped near 640 pt and centred; tables full width | OS | The form fills the page with 20 pt insets (`Window/SettingsPageViewController.swift:163-169`). The page widens with the window (`Window/SettingsWindowController.swift:175`). List pages already declare `prefersWideWindow` (`Pages/SettingsHostedEditor.swift:209`) | misses | Cap the form's width and centre it in `SettingsPageViewController`, except for pages with `prefersWideWindow` or a filling view. |
| 4d | Dependent rows indented 20 pt | OS | `refinementIndent = 20` (`Window/SettingsFormRenderer.swift:440`) | meets | – |
| 4e | Dependent rows disabled, never hidden | OS | Visible conditions hide rows and groups (`:187`, `:424-425`). Pages use `.visible(` 57 times, against 53 enabled conditions | misses | Audit the 57 uses. Many are profile-type or host conditions (terminal versus browser, Edit Session), where hiding is right. Turn into enabled conditions only the ones that depend on another setting. One page per commit, with snapshots updated. |
| 5a | Card radius and fill | SS | Radius 10 on every OS version (`:1943`). The fill is a custom white or black alpha (`:450-454`). The border is clear except under Increase Contrast (`:457-470`) | partial | Use radius 12 on macOS 26 and later. Try `quaternarySystemFillColor` against the custom fill in both appearances, and keep the Increase Contrast border. |
| 5b | Row: icon, title, wrapping description, trailing control | SS | A row has a leading title and trailing controls (`:1-16`, `:1986-2080`), with no per-row icon or description | partial | Add an optional row description (shared with 4b) before any icon support. |
| 5c | Booleans as trailing small `NSSwitch` | SS | Checkboxes lead, with the title after them (`docs/settings-rewrite.md:788`) | misses | Add a renderer option that draws a boolean node as a trailing small `NSSwitch`. Default it off and gate it behind an advanced setting, so that defaults never change silently. |
| 5d | Sheets as chevron link rows | SS | Sheets open from push buttons such as “Configure…” (`Pages/PointerGeneralPage.swift:117-123`). `SettingsLink` gives web-style links within the window (`Window/SettingsLink.swift`) | misses | A button node style that draws a full-width row with a trailing chevron, used for buttons that open sheets. |
| 6 | Tinted icon tiles | SS | Plain symbols, 18 pt wide (`Window/SettingsWindowController.swift:1800-1801`, `:1912-1921`) | misses | An optional tint per `SettingsCategory`, drawn as a rounded tile by the sidebar cell. Lowest priority. |
| 7a | Software Update identity row | PLUS | The page has channel and check settings plus a nightly-build note (`Pages/GeneralPages.swift:52-100`). There is no app icon or version row | misses | A non-searchable header node with the app icon, name and version, built from the bundle. |
| 7b | Search filters the sidebar | PLUS | Search swaps the outline for a results list of settings (`Window/SettingsWindowController.swift:1229-1256`) | partial | Already richer than filtering places. Propose keeping it as it is. |
| 7c | Advanced: “Modified only” and per-row reset | PLUS | The hosted classic table (`Pages/SettingsHostedEditor.swift:206-215`) has no filter. The form has a non-default bar (`Window/SettingsFormRenderer.swift:190-210`) and “Reset to …” on fields (`:525-532`, `:1504`) | misses (Advanced), partial (form) | Add a “Modified only” toggle to `iTermAdvancedSettingsViewController`'s filter. That is a classic-code change, so check the swift-migration claims before touching it. |
| 8a | Advanced as one table with sticky group rows | OS | `setFloatsGroupRows:YES` and `isGroupRow` (`iTermAdvancedSettingsViewController.m:291`, `:746`) | meets | – |
| 8b | Accessibility labels and help on every control | OS | Labels are set for every built control (`Window/SettingsFormRenderer.swift:1227-1229`) and for help buttons (`:892`). Identifiers come from node bindings (`:1229`) | meets (labels), partial (help) | Expose `.help` text as `accessibilityHelp` on the control (`:1227`). |
| 8c | Semantic colours only | OS | Text uses `labelColor`, `secondaryLabelColor` and `disabledControlTextColor` (`:120`, `:181`, `:428`). The group fill is hand-made (`:450-454`) | partial | Same change as 5a. |

## Proposed contributions, ranked

1. **Footer and description text from existing help (4b, 5b, 8b).** This is the largest
   visible step toward the target, and it needs no new strings. It touches only the
   renderer, behind a test in `ModernTests/SettingsWindowTests.swift`.
2. **Disabled rather than hidden for setting-dependent rows (4e).** This is a per-page audit
   of the 57 `.visible(` uses. Each commit covers one page and updates its state snapshot.
3. **Flatter navigation (2a).** Promote General's pages to the top level in
   `SettingsNavigation.tree`, keeping their identifiers. This is one file plus path and
   router test updates.
4. **Width cap, steady window size and a smaller minimum (1d, 1f, 4c).** Centre a capped
   column, let pages scroll instead of growing the window, and lower the least width.
   Width tests need to run in all locales on a Mac.
5. **Search in the toolbar (1g).** Move the existing field into an
   `NSSearchToolbarItem` and keep ⌘F. Search and results are unchanged.

The switch style (5c), chevron rows (5d), tiles (6) and the identity row (7a) are separate,
lower-priority proposals, each gated so that no default changes silently.
