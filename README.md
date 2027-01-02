# Hollows Personal Wardrobe Scaler

**Developer:** Hollow

Compiled Wardrobe Scaler releases and the shared Dalamud repository manifest for both of Hollow's plugins. The source code is private. Developed by Hollow with the assistance of ChatGPT. 100% vibe-coded. Intended only for Hollow and friends with her permission.

## Install and update through Dalamud

1. If you previously used a developer installation, unload it and remove its old Dev Plugin Location.
2. Open `/xlsettings` and select **Experimental**.
3. Add this URL under **Custom Plugin Repositories** and save:

   `https://raw.githubusercontent.com/HollowMcTollow/HollowsWardrobe-Scaler-Releases/main/repo.json`

4. Open `/xlplugins` and install either or both plugins:
   - **Hollows Personal Wardrobe Scaler** — `/wr` or `/wardrobescale`.
   - **[Hollows Venue Automation](https://github.com/HollowMcTollow/Hollows-Venue-Automation)** — `/venue`.
5. Future published updates appear in the Dalamud plugin installer. Existing installations update normally; no new repository URL is needed. Venue Automation has its own independent releases and source repository. Use only the shared link above to avoid duplicate plugin entries.

Wardrobe Scaler requires Dalamud API 15, Glamourer, and Customize+ IPC 6.4 (or compatible 6.x); follow mode also requires Penumbra. See the Venue Automation repository for its separate requirements and changelog.

## Version 1.2.3.0 — Copy saved profiles

- In **Profiles**, select the destination Character Select+ character, Penumbra collection, and normal Customize+ profile first. In **Copy saved profile**, choose an existing saved Wardrobe Scaler profile (including the current profile or saved manual profiles).
- Choose General, Advanced Tops, Top Exceptions, or Skirt Bones independently. Preview the resulting rule counts and confirm before replacing any selected sections.
- Check exact template attachments on the destination. If templates are missing or rules conflict, use **Copy into editor (review before saving)**, adjust the rules, then save. No incompatible copy is saved.
- Copy saves only the selected unloaded collection/profile. Source rules, unchecked sections, global shared rules, existing collection mappings and live appearance remain unchanged. Copy does not create or modify Customize+ templates.
- The in-game guide explains the new workflow. No new dependencies, configuration migrations, or command changes.
- Verification: 332 automated wardrobe checks passed (20 new). Windows release build and DLL/manifest version checks passed against Dalamud API 15. Live in-game testing of this update is pending.

## Version 1.2.2.0 — Standalone Wardrobe Scaler

- Renamed the plugin to **Hollows Personal Wardrobe Scaler** and separated venue automation into its own plugin, **Hollows Venue Automation**.
- Restored the tested wardrobe-only implementation: General, Advanced (Tops, Skirt Bones, Top Exceptions), Profiles and Settings; remembered top template selection and profile-specific bulk changes remain available.
- Removed the venue tabs, Honorific/Moodles automation, macro scheduler and venue commands from Wardrobe Scaler. Legacy venue and macro JSON is retained only for import by the standalone plugin; it does not run in this plugin.
- Kept the existing `WardrobeScale` internal ID, custom repository URL, clothing rules, `/wr` and `/wardrobescale` commands, themes and one-time disclaimer acknowledgment.
- If updating from the combined plugin while venue automation is active, first stop venue automation and restore your normal Honorific/Moodles; install the separate venue plugin only when available to you.
- Verification: 312 automated wardrobe checks passed; packaged DLL version 1.2.2.0, Dalamud API 15 and package SHA-256 verified against the recorded build. Hollow confirmed the exact split build working in-game.

## Version 1.2.0.0 — Venue Automation (previous combined release)

Formerly **Hollows Wardrobe Scaler**. The display name has changed to **Wardrobe/Venue Helper**, but the existing repository URL, plugin ID, commands, saved settings and disclaimer acknowledgment remain the same.

- **Venue Automation:** save multiple house addresses per character and edit or remove them from the Saved Venues section.
- Automatically apply a saved Honorific and a Moodle preset (or individual Moodles) upon entering the house.
- Restore your normal Honorific selection and chosen Moodle preset when leaving the house or turning venue automation off.
- Private rooms count as part of the same estate. The plugin checks once after a room transition to recover missing venue Moodles.
- Optional, explicitly confirmed Replace All behavior for removable Moodles. Venue Automation is off by default and independent of clothing automation.
- **Important:** Disable Sticky in Moodles for any status you want Venue Automation to automatically remove or replace. Locked statuses may still remain. The in-game warning uses larger text.
- Honorific IPC 3.2 and Moodles IPC 4 are needed for their respective integrations. Use `/wr venue` or open the Venue Automation tab.

Hollow confirmed the preceding venue beta working in-game after disabling Sticky on the affected Moodles.

361 automated checks passed. Compiled against Dalamud API 15 with zero warnings or errors; verified the packaged DLL and manifest. The final display-name and warning changes have not been hand-tested in-game.

## Version 1.1.2.0

- **Advanced → Tops → Change all saved top templates:** choose a different attached Customize+ template, press **Change all saved tops...**, review the affected count and profile/collection, and confirm or cancel.
- Only existing profile-specific top rules in the selected profile or collection change. Shared rules, other characters/collections, General, Top Exceptions and Skirt Bones remain untouched.
- The plugin verifies the confirmed rule snapshot and live template attachment again before saving. A stale confirmation cancels instead of changing a different context.
- Updated the in-game guide. No configuration migration or command changes.

312 automated checks passed; compiled against Dalamud API 15 with zero errors or warnings. Package verified; Hollow confirmed it working in-game.

## Version 1.1.1.0

- **Advanced → Tops:** new tops reuse the last deliberately selected or saved template, making it quicker to create several top rules using the same template.
- Existing rules show their own saved template and scope. Sticky selection is separate for each character, profile and collection while the plugin is loaded; each save still rechecks template attachment.
- All other features and chat commands remain unchanged from 1.1.0.0.

293 automated checks passed; compiled with zero errors or warnings. Hollow confirmed this version working in-game.

## Version 1.1.0.0

- **Advanced → Top Exceptions:** choose specific clothing items that should use your configured no-top template. This affects only the selected items and is saved per profile. Exceptions can also be edited for unloaded Character Select+ profiles.
- **Chat commands:** `/wr` and the original `/wardrobescale` support the same commands. Use `/wr help` to see all commands for opening tabs, starting/stopping automation, refreshing catalogs, status, and the guide. If the short command is already taken, use `/wardrobescale`.
- **Themes:** Monochrome is the default for new installations and appearance resets. Trans Pride is now named Pink and Blue; the palette and all existing saved themes remain unchanged.
- **Disclaimer:** the original one-time acknowledgment remains in place. Existing acknowledgments stay valid after updating. The disclaimer and Settings → About now include the supplied 49-frame animated GIF.
- The in-game guide includes the new commands and Top Exceptions.

280 automated checks passed; compiled with zero warnings or errors. Saved configuration migration and the animation atlas were verified. Live in-game testing of this build has not been performed.

## Version 1.0.2.0

- Click **Open Guide** on any tab to open a simple, in-game guide with eight topics.
- Larger section headings and separate panels for General's four setup steps make the full UI easier to read. Simple UI stays compact.
- No changes to your existing presets, disclaimer acknowledgment, or automation timing.

## Version 1.0.1.2

- **General → Template with no top:** choose Nothing only (default), Emperor's New Robe only, or Both. Existing users who want the previous behavior should select Both.
- The same preference can be edited for unloaded Character Select+ profiles.
- Installed version shown in the main window title.
- Support contact: **Hollow - Narastu** (also shown in Settings and the disclaimer).

## Version 1.0.1.0

- New and existing installations must acknowledge a one-time disclaimer before the plugin resumes automation.
- **Settings → About** shows the installed version, **Read Disclaimer**, and the original acknowledgment date/time.
- Future updates retain the original acknowledgment; there is no reset option in the plugin.

## Version 1.0 features

- **Advanced → Tops**: assign clothing-specific scaling templates.
- **Advanced → Skirt Bones**: assign skirt-only templates to dresses and leg-slot skirts, independently of top scaling.
- **Profiles**: edit unloaded Character Select+ presets, with optional source mapping.
- **Settings**: chat logger, seven themes and Simple UI.
- **Apply to all characters**: share a compatible rule, with profile-specific exceptions.

Use separate, non-overlapping Customize+ templates for top and skirt bones. Both default top templates must still be configured before starting automation.

## Changelog

Current version: **1.2.3.0**.

- [1.2.3.0 — Copy saved wardrobe profiles](CHANGELOG.md#1230--copy-saved-wardrobe-profiles)

- [1.2.2.0 — Hollows Personal Wardrobe Scaler (standalone)](CHANGELOG.md#1220--hollows-personal-wardrobe-scaler-standalone)

- [1.2.0.0 — Wardrobe/Venue Helper and Venue Automation](CHANGELOG.md#1200--wardrobevenue-helper-and-venue-automation)
- [1.1.2.0 — Bulk change saved top templates](CHANGELOG.md#1120--bulk-change-saved-top-templates)
- [1.1.1.0 — Remember Advanced top template](CHANGELOG.md#1110--remember-advanced-top-template)
- [1.1.0.0 — Top Exceptions, chat commands and animated decoration](CHANGELOG.md#1100--top-exceptions-chat-commands-and-animated-decoration)
- [1.0.2.0 — In-game guide and cleaner sections](CHANGELOG.md#1020--in-game-guide-and-cleaner-sections)
- [1.0.1.2 — No-top detection choices and support contact](CHANGELOG.md#1012--no-top-detection-choices-and-support-contact)
- [1.0.1.0 — One-time disclaimer and installed version](CHANGELOG.md#1010--one-time-disclaimer-and-installed-version)
- [1.0 — Skirt Bones, Profiles, shared rules, themes and chat](CHANGELOG.md#1000--version-10)
- [0.4.6.0 — Advanced top rules and full template library](CHANGELOG.md#0460)
- [0.4.5.0 — Advanced tab (private beta)](CHANGELOG.md#0450)
- [0.4.4.0 — Settings UI refresh](CHANGELOG.md#0440)
- [0.4.3.0 — First public repository release](CHANGELOG.md#0430)

[View the full changelog](CHANGELOG.md) for version-by-version changes, improvements and verification notes.
