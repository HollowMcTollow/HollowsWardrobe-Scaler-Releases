# Hollows Wardrobe Scaler

**Developer:** Hollow

Compiled releases and the Dalamud repository manifest. The source code is private. Developed by Hollow with the assistance of ChatGPT. 100% vibe-coded. Intended only for Hollow and friends with her permission.

## Install and update through Dalamud

1. If you previously used a developer installation, unload it and remove its old Dev Plugin Location.
2. Open `/xlsettings` and select **Experimental**.
3. Add this URL under **Custom Plugin Repositories** and save:

   `https://raw.githubusercontent.com/HollowMcTollow/HollowsWardrobe-Scaler-Releases/main/repo.json`

4. Open `/xlplugins`, find **Hollows Wardrobe Scaler**, and install. Use `/wr` or `/wardrobescale` to configure the plugin.
5. Future published updates appear in the Dalamud plugin installer. Existing installations update normally; no new repository URL is needed.

Requires Dalamud API 15, Glamourer, and Customize+ IPC 6.4 (or compatible 6.x); follow mode also requires Penumbra.

## Version 1.1.2.0

- **Advanced → Tops → Change all saved top templates:** choose a different attached Customize+ template, press **Change all saved tops...**, review the affected count and profile/collection, and confirm or cancel.
- Only existing profile-specific top rules in the selected profile or collection change. Shared rules, other characters/collections, General, Top Exceptions and Skirt Bones remain untouched.
- The plugin verifies the confirmed rule snapshot and live template attachment again before saving. A stale confirmation cancels instead of changing a different context.
- Updated the in-game guide. No configuration migration or command changes.

312 automated checks passed; compiled against Dalamud API 15 with zero errors or warnings. Package verified; live in-game testing pending.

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

Current version: **1.1.1.0**.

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
