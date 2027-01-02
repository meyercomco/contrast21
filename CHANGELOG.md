# Changelog

## 2.7.0 - 2027-01-02

### Improved

- In Pick, press **Ctrl+Shift+U** to undo a color change or **Ctrl+Shift+R** to redo it. Hold **Ctrl** to see the available shortcuts.
- Keyboard labels in Settings and Help now match the surrounding text in all ten languages.

## 2.6.0 - 2027-01-01

### Improved

- Use **Ctrl+Shift+Plus** and **Ctrl+Shift+Minus** to resize text, icons, and controls from 80% to 200%. Contrast 21 remembers the size. Press **Ctrl+Shift+0** to reset it to 100%.
- The color tuner opens closer to Pick when panels are side by side. It stays centered when Pick is the only panel or panels are stacked.
- Simplified the eyedropper and Harmony instructions in all ten languages.

### Fixed

- Holding **Shift** while using the Windows eyedropper now slows mouse movement to 75% of normal speed.
- **Ctrl+Shift+K** now announces Pick and the current contrast ratio even when the heading already has focus.
- English color pick announcements now give the foreground or background, the hex code, “selected,” and the contrast ratio in that order.
- With Grid open, **Ctrl+Shift+Arrow** now previews the tile next to the center in the chosen direction, even when focus is outside the grid. Each press updates the preview without moving focus.
- Arrow keys now move focus between Grid tiles without changing the selected color. A single rounded green border follows the focused tile or the center copy icon.

## 2.5.3 - 2026-12-31

### Improved

- Made panel titles reachable with **Tab**, followed by the panel’s Close button.
- Made the live sample and WCAG results in Preview separate Tab stops so screen readers can read each block in full. The Accessibility summary in Pick also uses a single Tab stop.
- Updated **Ctrl+Shift+K** and the Pick button to focus the Pick heading and current contrast ratio together.
- Clarified how to import hex colors in My Colors and cleaned up imported color names.

### Fixed

- Opening a panel with the mouse or a keyboard shortcut now moves focus to its title.

## 2.5.2 - 2026-12-30

### Improved

- Arranged color presets in rainbow order, with shades from dark to light and neutrals last.
- Reduced repetitive screen reader announcements while navigating tools and adjusting colors.
- Announced sampling start and cancellation, plus the selected hex code and contrast ratio.
- Added **F2** on Windows to hear the color under the eyedropper without selecting it.
- Refreshed Store screenshots in all ten languages, including a 200% view of the Windows eyedropper.

### Fixed

- Kept keyboard focus on the eyedropper when sampling ends.
- Fixed six-digit hex entry so the tuner no longer expands the first three digits as you type.

## 2.5.1 - 2026-12-29

### Added

- The Windows eyedropper now shows live contrast below the hex code. A diagonally split swatch previews the sampled color against the unchanged color, with foreground on the upper left and background on the lower right.

### Improved

- The eyedropper labels have less rounded corners, and both color swatches have slightly rounded corners.
- Pick, Copy, and Tune no longer show hover tips in the foreground and background panels. Their localized screen reader labels remain available.
- In My Colors, each imported collection's copy button stays beside its last swatch, even when the row wraps.

### Build and documentation

- Added PowerShell quick-start commands for browser and Windows previews, production web builds, and signed MSIX packages.

## 2.5.0 - 2026-12-23

### Improved

- Pick now names the color and contrast target in snap suggestions. Web colors is now called Color presets, and Preview uses a new sample sentence in all ten languages.
- The English window title matches the Microsoft Store listing.

### Build and documentation

- Local web and Windows builds now write to `build/web/` and `build/msix/`. Run `npm run clean` to remove the entire `build/` folder, including staged screenshots, without clearing Rust caches.
- Removed old MSIX packages from version control and simplified the Windows, Ubuntu and Microsoft Store submission instructions.

## 2.4.1 - 2026-12-23

### Accessibility

- Screen readers announce foreground and background color changes, including settled adjustments and changes made from any panel.
- Clipboard feedback is announced consistently from Pick, Harmony, and My Colors, including repeated copies. Announcements are localized in all supported languages.

## 2.4.0 - 2026-12-23

### Improved

- Harmony starts on the picker background. Use Angle and Spread to move the generated colors, or Recenter on either picker color without changing the pair.
- Both contrast palettes count the original pair as their first swatch and show its actual contrast. AA/AAA snapping applies only to alternatives.
- Updated the Microsoft Store screenshot guide with sample colors and capture instructions.

### Fixed

- When no color can meet the selected contrast target, Harmony shows the wheel colors and their actual contrast instead of repeating black or white.

## 2.3.0 - 2026-12-23

### Added

- Contrast21 reopens the panels you left open, in the same order, and restores the window size.

### Improved

- My Colors hides imported group titles, places each copy button beside its colors, and adds space around group dividers.

- Settings and Help now includes keyboard and mouse tips for the Pick panel in all supported languages.

### Fixed

- Ctrl+Shift+Arrow moves the Grid preview one step in the chosen direction.

- Clicking text or empty space in a panel now moves the blue sidebar dot to that panel.

## 2.2.2 - 2026-12-22

### Improved

- Refreshed panel help and sample text in all supported languages.
- The Windows eyedropper lens moves more smoothly.
- Hold Shift for slower mouse movement, or use Ctrl+Shift+Arrow for 25-pixel steps.

### Fixed

- The WCAG help link now opens from the Windows app.
- Panel shortcuts focus the panel title when opened and the sidebar button when closed.
- The blue dot in the sidebar now marks only the focused panel, not every open panel.

### Documentation

- Added Windows build and testing guidance.

### Windows release

- Windows MSIX package version 2.2.2.0.

## 2.2.1 - 2026-12-22

### Accessibility

- Hold Ctrl to see sidebar shortcuts. Use them to open and close panels.
- Use Ctrl+Shift+K for Pick and Ctrl+Shift+1, 2, or 3 for Harmony groups.
- Collapse All stays visible, even when every panel is closed.
- A red X marks contrast results that pass AA but not AAA.
- Settings includes translated help and a link to WCAG guidance.

### Windows release

- Windows MSIX package version 2.2.1.0.

## 2.2.0 - 2026-12-21

### Improved

- Pick stays open, and Preview has its own panel.
- Change theme and language in Settings.
- Pick and Preview offer AA and AAA contrast fixes.
- Pick and My Colors share Undo and Redo.
- Harmony color groups open and close independently.
- Grid and contrast results are easier to read in all ten languages.
- Updated Windows Store screenshots.

### Windows release

- Windows MSIX package version 2.2.0.0 and release files.

## 1.7.0 - 2026-12-21

### Improved

- The Windows app starts compact and resizes as panels open and close.
- Pick has a larger contrast ratio and clearer color controls.
- Translated results describe all five contrast checks.
- Panels have their own widths and clearer help text.

### Accessibility

- Move the Windows eyedropper one pixel at a time with the arrow keys.
- Enter or Space selects a color; Escape cancels. Focus returns to the starting control.
- The eyedropper announces the sampled color.

### Developer tooling

- Added Windows MSIX builds and VS Code tasks.

### Windows release

- Microsoft Store MSIX package version 1.7.0.0.

## 1.6.1 - 2026-12-07

### Improved

- Help text stays inside its panel.
- The sidebar stays on the right, even on small screens.
- Color cards are easier to select, and Ctrl+Shift+S focuses Swap.
- Harmony controls and contrast messages are clearer.
- Preview text uses fixed, readable sizes.

### Changed

- Harmony headings and help text are clearer.
- The eyedropper has a new icon.
- Updated translations for Harmony and Pick.

### Windows release

- Microsoft Store MSIX package version 1.6.1.0.

## 1.6.0 - 2026-11-16

### Improved

- Color controls adapt to narrow screens, keeping action icons together and moving the swap button beside the background card when the cards stack.
- Color tuner, copy, and picker actions are arranged consistently; passing AA and AAA badges use checkmarks.
- Harmony regeneration moves the wheel selection by 8–15% of a turn and preserves locked colors.
- Harmony palette tooltips are shorter, selected swatches have a subtler border, and English panel help explains palette selection and importing.
- Keyboard navigation, focus indicators, dialog handling, and screen reader feedback are more accessible.
- Updated screenshots.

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
