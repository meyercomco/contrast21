# Changelog

## Unreleased

## 2.2.1 - 2026-12-22

### Accessibility

- Show keyboard shortcuts on the tool rail and let panel shortcuts open or close their panels. Ctrl+Shift+K focuses Pick; Ctrl+Shift+1, 2, and 3 toggle the Harmony color groups.
- Keep Collapse All available in compact mode and show a failure icon for the AAA portion of mixed contrast results.
- Add localized keyboard and panel help and WCAG guidance to Settings.

### Windows release

- Windows MSIX package version 2.2.1.0.

## 2.2.0 - 2026-12-21

### Improved

- The compact Windows layout follows Microsoft’s Fluent Design System. Pick stays open, Preview has an eye icon, and the three-dot Settings panel is now the only place to change theme and language.
- Both color swatches now offer Pick, Copy, then Tune. Pick also shares Undo and Redo history with My Colors.
- Apply AA and AAA contrast fixes from Pick or Preview. Accessibility results now describe the requirements for each color pair in all ten languages.
- Grid removes the stray crosses and shows 50% thicker foreground bands. Harmony palettes expand independently, with a single heading and a separator below each open group.

### Windows release

- Windows MSIX package version 2.2.0.0.

## 1.7.0 - 2026-12-21

### Improved

- Contrast21 opens with a compact Picker. The desktop window expands and contracts as tools open and close, keeping the navigation rail on the right.
- The Picker shows a larger contrast ratio, labeled color swatches, and separate edit, copy, sample, and swap controls.
- Three localized sentences describe all five WCAG contrast checks for the current pair. Pass and fail decisions still use the unrounded ratio.
- Harmony, Grid, My Colors, and Settings use panel-specific widths. Grid ratings no longer cover ratios, and instructions use the full panel width.

### Accessibility

- The Windows eyedropper moves one screen pixel per arrow-key step. Enter or Space captures the color, Escape cancels, and focus returns to the initiating control.
- The eyedropper announces the sampled color after the pointer settles.

### Developer tooling

- Added native Windows MSIX packaging and VS Code tasks while preserving the WSL workflow.

### Windows release

- Microsoft Store MSIX package version 1.7.0.0.

## 1.6.1 - 2026-12-07

### Improved

- Panel footers now stay inside each panel instead of being pinned to the viewport bottom.
- The tools rail now stays on the right at all breakpoints, keeps icon access on small screens, and scales its logo to fit.
- Color card interactions in Pick are more consistent: the full foreground/background cards are clickable, icon controls have clearer hover/press states, and Ctrl+Shift+S focuses the swap button.
- Harmony controls now use a matching label/value style for brightness, and Harmony contrast callouts use clearer text with larger swatch chips.
- Pick live preview text was simplified, fixed to explicit 24px/16px sizes, and streamlined for readability.

### Changed

- Harmony contrast section labels now say “With my foreground/background”.
- The Harmony help sentence now says “Import a palette to save it.”
- The eyedropper icon now uses the new target design.
- Localization strings were updated across all supported languages for Harmony and Pick text updates.

### Windows release

- Microsoft Store MSIX package version 1.6.1.0.

## 1.6.0 - 2026-11-16

### Improved

- Color controls adapt to narrow screens, keeping action icons together and moving the swap button beside the background card when the cards stack.
- Color tuner, copy, and picker actions are arranged consistently; passing AA and AAA badges use checkmarks.
- Harmony regeneration moves the wheel selection by 8–15% of a turn and preserves locked colors.
- Harmony palette tooltips are shorter, selected swatches have a subtler border, and English panel help explains palette selection and importing.
- Keyboard navigation, focus indicators, dialog handling, and screen reader feedback are more accessible.

### Changed

- Harmony contrast headings no longer show or lock the reference color; they follow the active foreground or background.

## 1.5.1 - 2026-11-14

### Improved

- Harmony options line up on the left, with the checkmark in the label.
- Click a Harmony contrast swatch to apply that color.
- New screenshots and a clearer store description.

### Windows release

- Microsoft Store MSIX package version 1.5.1.0.

## 1.5.0 - 2026-11-13

### Added

- Ctrl+Shift+F and Ctrl+Shift+B jump to the foreground and background color tuners.

### Improved

- Color fields now say “Color” instead of “Color...”
- Color count, contrast, and Regenerate sit together under the Harmony wheel.
- Harmony swatches sit beside the wheel on larger screens, and above contrast palettes on smaller ones.
- Hex codes appear under Harmony and contrast swatches.
- Minimum contrast labels no longer end with a colon.
- Harmony controls sit beside the wheel, with brightness below.
- Harmony palettes stay to the right when there’s room, with lock and contrast on one line.

### Fixed

- Harmony markers spread around the selected hue.
- The swap colors button shows on small screens.
- Hue and saturation sliders work when the color is white or black.
- Lightness no longer shifts saturation.
- The color panel no longer scrolls sideways.
- Harmony’s Regenerate button makes new random palettes.

### Windows release

- Microsoft Store MSIX package version 1.5.0.0.

## 1.4.5 - 2026-11-07

### Added

- Microsoft Store titles and descriptions in all ten languages, collected in LISTINGS.md.
- Two new screenshots.

### Improved

- The language chooser shows English names beside native names.

### Windows release

- Microsoft Store MSIX package version 1.4.5.0.

## 1.4.4 - 2026-11-07

### Fixed

- Windows release builds accept both Windows and Unix line endings in the lockfile check.

### Windows release

- Microsoft Store MSIX package version 1.4.4.0.

## 1.4.3 - 2026-11-07

### Added

- Microsoft Store titles and descriptions in all ten languages.

### Fixed

- Light, dark, and system appearance are remembered.
- Contrast21 naming is consistent, including the page title.

### Windows release

- Microsoft Store MSIX package version 1.4.3.0.

## 1.4.2 - 2026-11-07

### Added

- English, Spanish, French, German, Brazilian Portuguese, Simplified Chinese, Japanese, Korean, Hindi, and Arabic.
- Choose a language in the tools rail, or follow the system language.
- Right-to-left layout for Arabic.

### Fixed

- System default follows browser language changes.
- Color slider gradients work in right-to-left layout.
- Language names are clearer for screen readers.

### Changed

- Translations live in one JSON file per language.
- Tests cover every required plural form.

### Windows release

- Microsoft Store MSIX package version 1.4.2.0.

## 1.4.1 - 2026-11-06

### Improved

- The Windows eyedropper hex label is smoother and easier to read.
- A thin grid on the lens helps you pick a specific pixel.

## 1.4.0 - 2026-11-05

### Fixed

- The Windows eyedropper no longer swaps red and blue.

### Changed

- Click to pick a color. Right-click to cancel.

### Windows release

- Microsoft Store MSIX package version 1.4.0.0.

## 1.3.9 - 2026-11-05

### Improved

- The Windows eyedropper is more stable, with the same following lens, color label, and crosshair.
- Unused Pick panel pieces, icons, and fonts are gone. Saved palettes are unchanged.

### Windows release

- Partner Center needs package versions that end in `.0`. Bump the patch number for a new package.
- Microsoft Store MSIX package version 1.3.9.0.

## 1.3.8 - 2026-11-04

### Improved

- Import My Colors as `color name: #hex`. Names can include spaces.
- In the Grid panel, Ctrl+Shift plus an arrow moves one cell.
- Shorter help text in Harmony, eyedropper, and contrast suggestions.
- The Windows eyedropper follows the pointer with a circular lens.
- Arrow keys move the pointer while the Windows picker is open.
- The window can be narrower than before.
- Copy a Harmony contrast set as CSS custom properties.
- The color refinement panel keeps its background and swatches without an extra scrollbar.

### Windows release

- Microsoft Store MSIX package version 1.3.8.0.

## 1.3.7 - 2026-11-01

### Improved

- Switch between light, dark, and system appearance.
- Faster keyboard shortcuts and navigation.
- A larger color wheel for refining colors.
- Apply Harmony colors to your foreground or background.

### Windows release

- Microsoft Store MSIX package version 1.3.7.0.

## 1.3.0 - 2026-10-30

### Improved

- The color panel stays centered on small screens and lines up with the selected color on desktop.
- Contrast ratios no longer shift the header.
- Choose AA or AAA for generated palettes. AAA is the default.
- Clearer foreground and background labels in the contrast grid.

### Windows release

- Microsoft Store MSIX package version 1.3.0.0.

## 1.2.0 - 2026-10-29

### Windows release

- The Microsoft Store MSIX is the default Windows package. Build it with `npm run package:msix`.
- Package identity matches Contrast21 - Accessibility Color Checker.

## 1.1 - 2026-10-28

### Improved

- Generate Harmony palettes from your background without changing the selected colors.
- Hold Shift for slower wheel movement. Brightness reaches pure black.
- Palettes of 5, 6, or 7 colors, with grouped Regenerate and Import buttons.
- See every imported swatch in My Colors, with editable names and copy-all buttons.
- Consistent Harmony and My Colors button styling.
- Pick is selected when the app opens. Clearer tool labels on small screens.
- Scrollbars sit against panel edges. Help and branding stay put.
- A blue icon on the tools rail and a compact wordmark in panel footers.

### Windows release

- Windows x64 app and MSI installer.
- Requires Microsoft Edge WebView2. Keep `WebView2Loader.dll` beside the standalone executable.
- Builds are unsigned.
