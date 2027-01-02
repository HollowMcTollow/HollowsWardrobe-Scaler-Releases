# Changelog

Changes to Hollows Personal Wardrobe Scaler (formerly Wardrobe/Venue Helper) are listed here, newest version first. Beta milestones are identified separately.

## 1.2.3.0 — Copy saved wardrobe profiles

**Released:** January 2, 2027

- In **Profiles**, select the destination Character Select+ character, Penumbra collection, and normal Customize+ profile first. In **Copy saved profile**, choose an existing saved Wardrobe Scaler profile (including the current profile or saved manual profiles).
- Choose General, Advanced Tops, Top Exceptions, or Skirt Bones independently. Preview the resulting rule counts and confirm before replacing any selected sections.
- Check exact template attachments on the destination. If templates are missing or rules conflict, use **Copy into editor (review before saving)**, adjust the rules, then save. No incompatible copy is saved.
- Copy saves only the selected unloaded collection/profile. Source rules, unchecked sections, global shared rules, existing collection mappings and live appearance remain unchanged. Copy does not create or modify Customize+ templates.
- The in-game guide explains the new workflow. No new dependencies, configuration migrations, or command changes.
- Verification: 332 automated wardrobe checks passed (20 new). Windows release build and DLL/manifest version checks passed against Dalamud API 15. Live in-game testing of this update is pending.

## 1.2.2.0 — Hollows Personal Wardrobe Scaler (standalone)

**Released:** January 2, 2027

- Renamed the plugin to **Hollows Personal Wardrobe Scaler** and separated venue automation into its own plugin, **Hollows Venue Automation**.
- Restored the tested wardrobe-only implementation: General, Advanced (Tops, Skirt Bones, Top Exceptions), Profiles and Settings; remembered top template selection and profile-specific bulk changes remain available.
- Removed the venue tabs, Honorific/Moodles automation, macro scheduler and venue commands from Wardrobe Scaler. Legacy venue and macro JSON is retained only for import by the standalone plugin; it does not run in this plugin.
- Kept the existing `WardrobeScale` internal ID, custom repository URL, clothing rules, `/wr` and `/wardrobescale` commands, themes and one-time disclaimer acknowledgment.
- If updating from the combined plugin while venue automation is active, first stop venue automation and restore your normal Honorific/Moodles; install the separate venue plugin only when available to you.
- Verification: 312 automated wardrobe checks passed; packaged DLL version 1.2.2.0, Dalamud API 15 and package SHA-256 verified against the recorded build. Hollow confirmed the exact split build working in-game.

## 1.2.0.0 — Wardrobe/Venue Helper and Venue Automation

**Released:** January 1, 2027

- New dedicated Venue Automation tab, off by default and separate from clothing automation. Multiple per-character house addresses, manual address entry or capture from a house interior.
- Read saved Honorific titles and all saved Moodles through their IPC catalogs; searchable, multi-select Moodles, explicit save, optional chat logs and /wr venue.
- Debounced interior housing detection ignores private-room identity. Entry applies temporary effects; exit or disable restores normal title selection and removes only newly applied venue Moodles, without refreshing pre-existing statuses.
- Reject unsafe sticky and chained Moodles; persist recovery per character before applying effects and retry cleanup if an IPC dependency is unavailable.
- Revised beta: fix Moodles catalogs and active-status reads to decode Dalamud's serialized ValueTuple data rather than expecting a native tuple. Missing safety metadata remains visible but cannot be selected.
- Revised preset beta: read saved Moodle presets, use native entry and restore presets, and explicitly opt into replacing non-preset statuses. Individual Moodle mode remains available. Saved Venues now has a separate visible Edit/Remove panel.
- After a room transition, check once for missing venue Moodles and restore only missing statuses (or use an Ignore Existing preset). Keep the existing working Honorific session.
- Renamed the displayed plugin, chat prefix, guide and disclaimer to Wardrobe/Venue Helper. The internal plugin ID, settings, commands and repository URL are unchanged.
- Added a prominently enlarged Sticky warning above the Moodle preset controls, including in Simple UI. Sticky and locked protections remain intact.
- Hollow confirmed the preceding Venue Automation beta working in-game after disabling Sticky on statuses that needed removal.
- Verification: 361 automated checks passed. Compiled against Dalamud API 15 with zero warnings or errors; verified the packaged DLL and manifest. The final display-name and warning changes have not been hand-tested in-game.

## 1.1.2.0 — Bulk change saved top templates

**Released:** January 1, 2027

- Added Advanced → Tops → Change all saved top templates: choose an attached replacement, review the exact count and selected profile/collection, then confirm or cancel.
- Only existing local top mappings that actually differ are replaced. Shared rules, other characters and saved profiles, General, exceptions and skirt rules remain unchanged.
- Stale rule snapshots, switched contexts and missing template attachments reject the operation; a save failure restores the original mapping in memory.
- Updated the in-game guide and added isolation, no-op, replay, attachment, context-switch and save-failure tests.
- Verification: 312 automated checks passed; compiled against Dalamud API 15 with zero warnings and errors. Package DLL and manifest versions verified. Live in-game testing pending.

## 1.1.1.0 — Remember Advanced top template

**Released:** December 29, 2026

- New tops in Advanced → Tops reuse the last template deliberately picked or saved, making bulk rule creation easier.
- Existing rules still show their own template and local/shared scope. Viewing them alone does not replace the remembered choice.
- Draft memory is separate by character, Customize+ profile and collection while the plugin is loaded; returning to a context restores its remembered choice.
- Every save still checks live attachment and No-top Exception rules. No rules are created automatically.
- The editor briefly locks during a pending attachment check so rapid selection cannot change the scope of another draft.
- Verification: 293 automated checks passed; build for Dalamud API 15 completed with zero warnings or errors. Package integrity verified. Hollow confirmed this version working in-game.

## 1.1.0.0 — Top Exceptions, chat commands and animated decoration

**Released:** December 29, 2026

- Added `/wr` and equivalent subcommands under the existing `/wardrobescale` alias, including automation controls, refresh, status, tab navigation, guide and help.
- Added Advanced → Top Exceptions and offline profile editing for selected tops that should use the no-top template.
- Retained the original first-launch disclaimer, one-time acknowledgment and Settings controls, including prior acknowledgment dates. All new operational commands respect the acknowledgment gate.
- Updated the in-game guide and description to include the new features and private-distribution notice.
- Monochrome is the default for new installations and appearance resets. Existing installations retain their selected colors. Trans Pride is renamed Pink and Blue without changing its palette or saved identifier.
- Added the supplied 49-frame animated GIF to the bottom of the welcome disclaimer and Settings → About. All frames and original timing are retained in one shared, display-sized texture atlas, requested only when visible. Playback pauses when neither image is visible.
- Verification: 280 automated checks passed; actual configuration migration preserved all saved themes, acknowledgment dates and existing profile rules; compiled against Dalamud API 15 with zero warnings and errors. The package was checked for integrity. Live in-game testing has not been performed.

## 1.0.2.0 — In-game guide and cleaner sections

**Released:** December 29, 2026

### Added

- **Open Guide**, available from the main overview on every tab. Opens a separate, resizable, scrollable window so users can follow the guide alongside the settings.
- Eight plain-language topics: first-time setup, no-top detection, Advanced tops, skirt bones, Follow Character Select+, editing another character, settings and chat, and troubleshooting. Use the topic dropdown or Previous / Next topic buttons.
- The guide follows the selected color theme and does not change plugin settings or scaling.

### Improved

- All four General steps now have their own panels, with increased spacing.
- Full UI section headings are 24% larger for readability. Simple UI keeps compact headings.
- Existing presets, disclaimer acknowledgments, window identities, scaling behavior and automation timing are unchanged.

### Verification

189 regression checks passed. Compiled for Dalamud API 15 with zero warnings or errors; the in-game layout still needs live verification.

## 1.0.1.2 — No-top detection choices and support contact

**Released:** December 29, 2026

### Added / changed

- **General → Template with no top** now has a **What counts as no top?** dropdown: Nothing only (default), Emperor's New Robe only, or Both.
- **Profiles** supports the same preference for unloaded Character Select+ collection/profile presets. The choice persists independently per profile; existing configurations with no saved preference use Nothing only. Select Both to retain the behavior of 1.0.1.0. Unselected built-in items use the clothed template. Extra invisible tops and independent skirt-bone rules remain unchanged.
- The main window title now displays the installed version automatically while preserving its saved window identity.
- Support contact **Hollow - Narastu** appears directly below Installed version in Settings and at the bottom of the disclaimer. Existing acknowledgment remains valid.

### Verification

189 automated checks passed, including all three detection choices, legacy defaults, profile switching, offline editing, and unchanged skirt behavior. Compiled for Dalamud API 15 with zero warnings or errors. In-game UI and switching still require live verification. Version number chosen by Hollow.

## 1.0.1.0 — One-time disclaimer and installed version

**Released:** December 29, 2026

### Added

- First-launch disclaimer, including Hollow's private-distribution notice, development credit to ChatGPT, and the 100% vibe-coded statement. Existing installations also receive the disclaimer on their first launch after updating.
- Explicit acknowledgment with an unchecked confirmation control. Automation waits until acknowledgment is successfully saved; existing profile settings are not reset.
- **Settings → About:** installed assembly version, a **Read Disclaimer** button, and a read-only acknowledgment status and original date/time.
- Installation-wide acknowledgment persists across future updates and character changes. Rereading the disclaimer or resetting appearance does not change it; there is no in-plugin reset. This local record is not tamper-proof or an access-control mechanism.

### Verification

166 automated checks cover existing rules and the new one-time acknowledgment logic, including save failure, repeated acknowledgment, and persistence on reload. Built for Dalamud API 15 with zero errors or warnings. In-game layout and behavior still require live verification.

## 1.0.0.0 — Version 1.0

**Released:** December 29, 2026

The first full release, promoted from Hollow's approved 0.4.7.4 beta.

### Added

- **Advanced → Skirt Bones:** independent scaling templates for body-slot dresses and leg-slot skirts. Matching dress rules take precedence; normal top scaling and the selected skirt template can run simultaneously.
- **Profiles:** configure rules for unloaded Character Select+ characters, including defaults, invisible tops, skirt rules and optional Customize+ source mappings. Save without applying live scaling.
- **Shared clothing rules:** choose **Apply to all characters** for top and skirt rules. Shared rules use verified template IDs; local overrides take precedence for the same equipment slot.
- **Settings:** local chat logger, seven UI themes (Violet, Monotone, Trans Pride, Ocean, Rose, Forest, White & Gold), and Simple UI.
- **Chat notifications:** successful top and skirt template changes appear locally with a pink plugin prefix and light-blue template name.

### Improved

- Separate Tops and Skirt Bones sections in Advanced, searchable item and template selectors, refreshed template libraries and live attachment checks before saving.
- Safe handling of missing skirt attachments or leg-slot data, and independent preservation of top and skirt targets.
- Existing settings, internal plugin name, command, and custom repository URL are unchanged.

### Verification

158 automated checks passed; the API 15 release build completed with zero errors or warnings. Hollow approved the tested beta for publication. Exhaustive in-game compatibility and performance have not been independently benchmarked.

### Versioning

- Patches: `1.0.0.1`, `1.0.0.2`, etc.
- Small features: `1.0.1.0`, `1.0.2.0`, etc.
- Major feature updates: `1.1.0.0`, `1.2.0.0`, etc.
- Reset lower-order numbers when a higher-order number increments.

## Private beta milestones included in 1.0

- **0.4.7.0** — Local chat notifications for successful changes.
- **0.4.7.1** — Pink plugin prefix and light-blue template names.
- **0.4.7.2** — Settings tab, themes and Simple UI.
- **0.4.7.3** — Profiles editor, shared clothing rules and White & Gold theme.
- **0.4.7.4** — Dress and leg-slot skirt-bone automation.

These builds were distributed privately for testing, not published as individual installer versions.

## 0.4.6.0

**Released:** December 29, 2026

### Added

- Advanced tab for assigning a specific Customize+ template to a selected top, with searchable body-slot items and a Use current top shortcut.
- Save, edit and remove multiple independent top-specific rules. Unassigned tops use the General clothed template; empty or invisible tops continue to use the no-top template.
- Advanced now browses the complete saved Customize+ template library, including unattached templates, and includes live attached templates that have not been saved to disk.
- Added a Refresh template lists button directly in Advanced, with automatic refresh when opening the template picker.

### Improved

- General and Advanced now use separate tabs with the existing charcoal-and-violet styling.
- The Advanced picker labels templates as attached or not attached to the selected profile, retains the selection during refresh and validates live profile membership before saving.
- Existing profile/collection settings and automatic switching behavior are preserved.

### Verification

60 automated checks passed; the API 15 build completed with zero errors or warnings. Hollow confirmed the private beta worked in-game before public release.

## 0.4.5.0

**Private beta** — not separately published; changes are included in 0.4.6.0.

- Added the dedicated Advanced tab, searchable top picker, current-top shortcut and saved top-specific template rules.
- Moved invisible-top settings into Advanced.
- Retained the General tab for default profile, clothed/no-top templates and automation.

51 automated checks passed during beta development.

## 0.4.4.0

**Released:** December 29, 2026

### Changed

- Restyled the settings window with a charcoal-and-violet palette, rounded panels, a clear automation status and a prominent start/stop action.
- Enhanced the searchable pickers and grouped clothing exceptions and invisible tops.
- Preserved existing settings, the internal plugin name and automation behavior.

### Verification

45 automated checks passed; live in-game layout and interactions have not been tested.

## 0.4.3.0

**Released:** December 29, 2026

### Added

- First release distributed through this Dalamud custom repository.
- The no-top picker now browses all saved Customize+ templates independently of the chosen profile.

### Changed

- Renamed the plugin to Hollows Wardrobe Scaler, by Hollow.
- Retained manual targeting, Character Select follow mode and existing settings.

### Verification

45 automated checks passed; live in-game interactions have not been tested.
