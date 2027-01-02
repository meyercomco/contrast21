# Contrast 21 - Accessibility Color Contrast Helper

Contrast21 helps you explore color combinations and create palettes that meet AA or AAA contrast requirements, with tools to sample screen colors, refine foreground and background pairs, pin palettes to your brand color, and check their WCAG contrast ratios.

## Windows quick start (PowerShell)

Install Node.js **22.20 or newer**. Open PowerShell in the folder containing
`package.json`. Run this once after cloning, or if `vite` is not recognized:

```powershell
npm.cmd ci --include=dev
```

### Preview in a browser

```powershell
npm.cmd run dev
```

Open <http://127.0.0.1:1420>. Press **Ctrl+C** to stop. `npm.cmd` runs the
same commands as `npm` without requiring PowerShell to run `npm.ps1`.

### Preview the Windows app (including the magnifying eyedropper)

For desktop preview and MSIX packaging, install [Rust via rustup (MSVC), WebView2
and Visual Studio Build Tools](https://v2.tauri.app/start/prerequisites/) with
**Desktop development with C++** and a Windows SDK. Stop the browser preview
first: Tauri starts its own dev server on port 1420.

```powershell
npm.cmd run tauri -- dev
```

### Build a signed Windows MSIX

```powershell
npm.cmd run package:msix:windows
```

This builds the web interface and desktop app, then writes
`build\msix\Contrast21_windows_x64.msix` and its support files.

### Build and preview the production web interface

```powershell
npm.cmd run build
npm.cmd run preview
```

Open the URL printed by the preview server.

## Features

- Generate palettes using a color wheel various harmony algorithms.
- Preview palette colors against your preferred foreground or background as you work.
- Optionally explore palette colors with snapping to WCAG AA or AAA contrast thresholds.
- Sample screen colors with a magnifying eyedropper to check foreground and background contrast values.
- Explore color pairs by walking a different directions of a contrast grid.
- Import, name, save, and copy color collections.
- Undo, redo, and revisit previous color selections.
- Choose light, dark, or system appearance.
- Select your preferred interface language.

Saved colors stay on your device. No account is required.

Built with React and Tauri, it runs as a browser interface or a desktop app.
Your saved colors stay on your device; no account or server is required.

The desktop app starts with **Pick** and a right-hand tool rail. Use **Preview**
to see sample text, or **Settings** to change the application theme and language.
Pick and Preview both offer contrast fixes. Pick and My Colors share the same
Undo and Redo history. Open tools to expand the window, or close them to return to Pick. Snapped and
maximized windows keep their size. When tools do not fit side by side, scroll
down or use the rail to bring an off-screen tool into view.

## Import My Colors

In **My Colors**, enter one `color name: #hex` per line, then select **Import**:

```text
Primary Blue: #005A9C
Ink: #1C1917
Copper: #B86A32
```

Names may contain spaces. Spaces around names, colons, and color values are
trimmed. You can also paste copied Harmony palette values such as
`--foreground: #F4FCFB;`: the leading `--` and trailing `;` are removed before
saving. Existing pipe-separated lists, bare color values, and JSON imports
remain supported.

## Keyboard shortcuts

Hold **Ctrl** to show the key for each available shortcut beside its label.
Press **Ctrl+Shift** with that key to use it. Shortcuts are off while the
eyedropper is active. While the color refinement panel is open, Tab stays inside
it until you close it with Escape or click outside it. Only the foreground and
background shortcuts work at that time.
Panel shortcuts focus the panel heading when opening and the corresponding rail
button when closing. Tab and Shift+Tab continue through the normal focus order.

In the Grid panel and the color refinement panel's color presets, the arrow keys
move between swatches, Home and End jump to the start or end of a row, and
Ctrl+Home or Ctrl+End jump to the first or last swatch. In the Grid panel,
Ctrl+Shift with an arrow previews the tile immediately next to the center in that direction.
This works whenever the Grid panel is open and leaves keyboard focus in place.
The refinement sliders change by one step with the arrow keys.

The Windows app draws a circular magnification lens around the pointer while
sampling. Below the hex code, the live contrast ratio compares the sampled
color with the unchanged color. The split square shows foreground on the
upper left and background on the lower right.
Hold **Shift** to slow mouse movement to 75% speed. Move one screen
pixel with the arrow keys or 25 pixels with **Ctrl+Shift+Arrow**. Click or press
Enter or Space to select a color; right-click or press Escape to cancel.
For a screen reader preview, press **F2** while sampling on Windows. This reports
the provisional color and contrast without selecting it. Pointer movement alone
does not announce colors. Selection reports the committed hex and contrast ratio.
Close Windows
Magnifier if the lens cannot start.

| Shortcut | Action |
| --- | --- |
| Ctrl+Shift+Plus / Ctrl+Shift+Minus | Enlarge or shrink text, icons, and controls in 10% steps (80%–200%). The app remembers the size. |
| Ctrl+Shift+0 | Reset interface size to 100% |
| Ctrl+Shift+K | Focus Pick's foreground color |
| Ctrl+Shift+P | Toggle Preview |
| Ctrl+Shift+H | Toggle Harmony |
| Ctrl+Shift+G | Toggle Grid |
| Ctrl+Shift+Arrow | With Grid open, preview the tile next to the center in that direction |
| Ctrl+Shift+M | Toggle My Colors |
| Ctrl+Shift+A | Toggle Settings |
| Ctrl+Shift+1, 2, or 3 | Toggle the corresponding Harmony color group while Harmony is open |
| Ctrl+Shift+F | Select the foreground color |
| Ctrl+Shift+B | Select the background color |
| Ctrl+Shift+S | Focus the swap foreground/background button |
| Ctrl+Shift+U | Undo the last color change in Pick |
| Ctrl+Shift+R | Redo the last undone color change in Pick |

## Languages

The interface supports English, Spanish, French, German, Brazilian Portuguese,
Simplified Chinese, Japanese, Korean, Hindi, and Arabic. Arabic uses a
right-to-left layout, including matching color slider direction.

Use **Language** in the tools rail to switch immediately. Languages are listed
in their native names. Your choice is saved on your device. **System default**
follows your browser or system language preferences, including browser language
changes while the app is open. Unsupported languages fall back to English.
Chinese variants use Simplified Chinese; Portuguese variants use Brazilian Portuguese.
Your saved color names remain as you entered them.

### Maintaining translations

The interface is translated with [i18next](https://www.i18next.com/) and
[react-i18next](https://react.i18next.com/). English (`src/locales/en.json`) is the
authoritative source. Each other language has one JSON file in `src/locales/`, with the
same nested keys.

Language choice resolves in this order: a saved explicit selection, then the first
supported entry in the system or browser languages (regional variants match their base language, so `es-MX` uses Spanish and `pt-PT` uses Brazilian Portuguese), then English. Users can change the language in the selector in the tab rail.

Keep translation keys stable and do not put translated text in internal identifiers,
storage keys, or color data.

## Ubuntu

Install Node.js 22.20 or newer, Rust and the [Tauri prerequisites for Linux](https://v2.tauri.app/start/prerequisites/#linux).
Open a terminal in the repository root and choose the package you need.

- **Install dependencies:** `npm ci`
- **Build the Debian package:** `npm run tauri -- build --config src-tauri/tauri.linux.conf.json` writes the `.deb` to `src-tauri/target/release/bundle/deb/`.
- **Build a Windows package from WSL:** With MinGW and Windows PowerShell available, `npm run package:msix` writes the MSIX to `build/msix/`.

## Submit a Microsoft Store update

1. **Publish a GitHub release.** Bump the patch version in the npm and Rust
   manifests and lockfiles. Push the commit to `main`, then push a new matching
   `v<major>.<minor>.<patch>` tag. GitHub Actions builds and publishes the release.
2. **Download the release on Windows.** From that tag's [GitHub Release](https://github.com/sodacrackers/Contrast21/releases),
   save the MSIX, certificate, install script and `SHA256SUMS.txt` together in a new folder.
3. **Verify and test.** Open PowerShell in that folder. These commands run
   the installer only if the MSIX checksum matches:

   ```powershell
   $msix = 'Contrast21_windows_x64.msix'
   $hash = (Get-FileHash $msix -Algorithm SHA256 -ErrorAction Stop).Hash
   if ((Get-Content .\SHA256SUMS.txt) -contains "$hash  $msix") {
       .\Install-Contrast21.cmd
   } else {
       throw 'MSIX checksum mismatch. Do not install.'
   }
   ```

   Check launch, color sampling, contrast results and keyboard accessibility.
   Record the tag, hash and result. If a test fails, fix it and start again with a new version.

4. **Submit in Partner Center.** Upload **only the MSIX you tested**. Confirm
   the version ends in `.0`, review capabilities including `runFullTrust`,
   update the [listing text](./LISTINGS.md) and [screenshots](./SCREENSHOTS.md)
   as needed, then submit.
