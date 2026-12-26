# HMI Bench Inspector

**HMI Bench Inspector** is a standalone, portable Windows desktop application for **Visual Regression Testing**, **X-Ray Image Comparison**, and **Figma / Android Layout Spec Verification** - engineered for **Android Automotive HMI** developers, QA engineers, and UI reviewers.

No Python environment, runtime, or external dependencies are required. Download, extract, and launch `HMI Bench Inspector.exe` directly on Windows 10/11 (64-bit).

---

## Key Features

### 1. Batch Folder Comparison & Mask / ROI Engine
- Compare entire **Baseline (Old)** and **Target (New)** screenshot folders (supports drag-and-drop folders, recursive subfolder matching, and Unicode paths).
- Automatic classification: `PASS`, `FAIL`, `MISSING`, `NEW`, and `SIZE_MISMATCH`.
- **Two-tier accuracy & speed**:
  - **Tier 1 (BLAKE3 Fast-Path):** Byte-identical screenshots pass instantly without image decoding.
  - **Tier 2 (Exact Pixel Diff):** RGBA per-channel comparison with configurable `Channel Tolerance (0-25)`, optional `Min Cluster Pixels` noise filter, and pixel-exact defect clustering (`Diff Boxes`).
- **Include ROI & Ignore Masks:** Visually draw green **Include ROIs** and red hatched **Ignore Masks** (e.g., ignore clock, status bar, or dynamic indicators), refine exact `(x, y, w, h)` coordinates, filter by filename glob pattern (e.g., `media_*.png`), and save/load profiles as `.json`.

### 2. Visual Inspector ("X-Ray" Overlay Comparison)
- Double-click any batch result or click **Open Pair...** to compare any two images manually (including mismatched resolutions, cropped views, or scrolled captures).
- **4 Inspection Modes (`1`-`4`):**
  - `[1] X-Ray / Onion Skin`: Adjustable overlay opacity (`0-100%`) + **False-Color Tint** (Cyan Layer A + Red Layer B so matching areas neutralize and 1px shifts pop vividly).
  - `[2] Difference (|A - B|)`: Amplified pixel difference view with `1x-10x` gain.
  - `[3] Split Curtain`: Interactive draggable vertical or horizontal divider.
  - `[4] Flicker / Blink`: Automated A↔B blinking (`150-1500 ms`) + instant manual flip (`Tab`).
- **Independent Layer B Transform & Auto-Align:**
  - Unlock Layer B to drag freely, edit `Offset X/Y` & `Scale X/Y`, scale directly by Density (`B × Density` / `B ÷ Density` for `1x dp` Figma overlays), and fine-nudge by `1 px` (Arrow keys) or `10 px` (`Shift + Arrow`).
  - **Auto-Align by Anchor (`A`):** Draw a box around any stable UI landmark on Layer A to align Layer B automatically with confidence scoring.
- **Smooth Ultrawide Navigation:** Cursor-centered zoom (`10%-3200%`), crisp nearest-neighbor rendering at `>= 400%`, pixel grid at `>= 800%`, **Diff Regions Navigator** to jump straight to each defect box, and one-click `Boxes` toggle to show/hide red diff bounding boxes.

### 3. Layout Inspector, Measurement & Figma Color Toolkit
- **Directly Editable Density (`DPI` & `Scale`) + Flexible Units (`px` / `dp` / `px & dp`):**
  - Edit `DPI` or `Scale (x)` directly on the toolbar, or click **Calc** to derive Density automatically from Screenshot `px` vs Figma Artboard `dp`.
  - Switch display & ruler units globally (`U`) between `px & dp`, `dp` (for DP-only Figma designs), and `px`.
- **Layout Inspector & Landmark Spacing:**
  - **Layout Redlines:** Select any measurement `Box` (`V`) to display 4-way margins to enclosing Guides/borders, or hover another `Box` to inspect exact sibling gaps and inner padding.
  - **Smart Edge Snapping (`S` or hold `Alt`):** Cast 4-way edge rays in real time; click to pin the detected element bounds.
  - **Landmark Pins (`P`):** Drop numbered markers (`M1 → M2 → M3...`) with optional UI Edge Snap and automatic `ΔX`, `ΔY`, and distance chains.
  - **Line Ruler (`R`, hold `Shift` for H/V lock)**, **Box Bounds (`B`)**, **Rulers & Draggable Guides** with automatic **Guide Gaps**, **Figma Spec Check** (with customizable `±dp` / `±px` tolerance), and **Export Annotated PNG**.
- **Color & Accessibility Toolkit:**
  - **15×15 Pixel Loupe** following precision tools.
  - **Eyedropper (`I`):** Samples Layer A and Layer B side-by-side with live `CIEDE2000 ΔE`, 1-click copy (`#RRGGBB`, `#AARRGGBB`, `Color(0xFFRRGGBB)`, `rgb(...)`), **Figma HEX Delta E comparison**, and **WCAG 2.1 Contrast Ratio** (`AA` / `AAA` checks).

### 4. Standalone HTML Report & User Preferences
- **Single-File HTML Report:** Export a self-contained `.html` report with embedded images, status filters, filename search, interactive **Diff Overlay / Baseline / Target / Side-by-Side** tabs, bounding-box coordinate tables, and lightbox zoom - shareable offline with zero external files.
- **Dark (Black / Gray) & Light Theme (`Ctrl+T`):** Instant theme switcher in the top-right corner.
- **Automatic Persistence:** Remembers your folders, mask profile, theme, Density, Unit mode, tolerances, overlay toggles, and automatically reopens your last inspected image pair on startup (configurable in `File → Auto-Reopen Last Pair on Startup`).

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Dependencies:** None (fully self-contained portable executable)
- **Recommended RAM:** 4 GB+

---

## Quick Start

1. Download **`HMI Bench Inspector.7z`** from this repository (or the **Releases** page).
2. Extract the archive using [7-Zip](https://www.7-zip.org/) (or Windows 11 built-in extractor) to any folder on your PC.
3. Double-click **`HMI Bench Inspector.exe`** to launch.

> **Windows SmartScreen Note:** Because this portable build is unsigned, Windows Defender SmartScreen may display *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to start the application.

---

## Basic Workflows

### Batch Visual Regression Testing
1. Open the **Batch Comparison** tab and select (or drag & drop) your **Baseline (Old)** and **Target (New)** folders.
2. *(Optional)* Click **Edit / Draw Masks...** to define Include ROIs and Ignore Masks, or load a saved `.json` profile.
3. Adjust `Channel Tolerance` (`0` for pixel-exact comparison) and click **Run Comparison**.
4. Filter results by status (`Failed`, `Passed`, `Missing`, `New`, `Size Mismatch`), double-click any row to inspect it in **Visual Inspector**, or click **Export HTML Report** to generate a shareable report.

### Figma vs Screenshot Inspection
1. Switch to **Visual Inspector (X-Ray)** and click **Open Pair...** to load your Figma export (Layer A) and device screenshot (Layer B).
2. Enter your device **DPI** or **Scale** (or click **Calc**) on the toolbar, and select `Unit: dp` (or `px & dp`).
3. If your Figma export is `1x dp`, use **B ÷ Density** or **B × Density** in the **Align & Diffs** panel, then click **Align (A)** and drag a box around a stable icon to snap both layers together.
4. Use `[1] X-Ray` (with **Tint**), `[2] Diff`, `[3] Split`, or `[4] Flicker` to spot sub-layout shifts, and press `S` / `B` / `R` / `P` / `I` to verify spacing and colors.

---

## Keyboard Shortcuts (Visual Inspector)

| Shortcut | Action                                                    |
| --- |-----------------------------------------------------------|
| `1` / `2` / `3` / `4` | Switch mode: X-Ray / Difference / Split Curtain / Flicker |
| `Tab` | Flip Layer A ↔ Layer B manually                           |
| `Mouse Wheel` | Zoom at cursor (`10%` - `3200%`)                          |
| `Space + Left Drag` or `Middle Drag` | Pan canvas                                                |
| `F` / `0` | Fit to Screen / 100% Actual Size                          |
| `V` | Select Box/Pin (Layout Inspector) or Pan                  |
| `R` | Line Ruler (hold `Shift` to lock horizontal/vertical)     |
| `B` | Box Bounds measurement tool                               |
| `S` or hold `Alt` | Smart Edge Snapping (Figma Redline; click to pin element) |
| `P` | Landmark Pin (`M1 → M2 → M3` distance chain)              |
| `I` | Eyedropper (Color A/B, Figma Delta E, WCAG Contrast)      |
| `A` | Auto-Align by Anchor ROI                                  |
| `U` | Cycle Display Unit (`px & dp` / `dp` / `px`)              |
| `↑ ↓ ← →` / `Shift + Arrows` | Nudge unlocked Layer B by `1 px` / `10 px`                |
| `Ctrl+T` | Toggle Dark / Light theme                                 |
| `Ctrl+O` / `Ctrl+Shift+O` | Open Image Pair Manually / Reopen Last Pair               |
| `Ctrl+1` / `Ctrl+2` | Switch between Batch Comparison and Visual Inspector      |

---

## Quick Tips

- **Hide red diff bounding boxes:** Uncheck **`Boxes`** in the top-left overlay bar above the ruler.
- **Delete misplaced Lines, Boxes, or Pins:** Open the right panel → **Measure & Layout** tab → select the item in **Lines & Boxes** or **Landmark Pins (P)** → click **Delete** (or **Clear All** / **Clear Pins**).
- **Reset all saved settings:** Go to `File → Reset All Preferences to Default...`.
