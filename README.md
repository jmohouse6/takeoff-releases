# Takeoff Releases

Public binary releases for **Takeoff** — a pure-Rust PDF viewer, editor, and plan-takeoff workbench for construction and painting bids (built on open-source [PdfCraft](https://github.com/storytold/pdfcraft)).

Works completely offline: no account, no telemetry, no cloud.

## Latest Release (`v0.23.1-takeoff.1`)

| Platform | Download | Notes |
|---|---|---|
| **Windows x64** | [pdfcraft-takeoff-windows-x64.zip](https://github.com/jmohouse6/takeoff-releases/releases/latest/download/pdfcraft-takeoff-windows-x64.zip) | Portable `.zip` (`pdfcraft.exe` + `pdfcraft-cli.exe`). Static C runtime — no installer or Visual C++ redistributable required. |
| **Linux x64** | [pdfcraft-takeoff-linux-x64.tar.gz](https://github.com/jmohouse6/takeoff-releases/releases/latest/download/pdfcraft-takeoff-linux-x64.tar.gz) | Tarball containing `pdfcraft` (desktop app) and `pdfcraft-cli`. |
| **Checksums** | [SHA256SUMS.txt](https://github.com/jmohouse6/takeoff-releases/releases/latest/download/SHA256SUMS.txt) | SHA-256 verification for all release archives. |

Browse all releases: https://github.com/jmohouse6/takeoff-releases/releases

## Quick Start

### Windows
1. Download and unzip `pdfcraft-takeoff-windows-x64.zip`.
2. Double-click `pdfcraft.exe` to launch the desktop app (settings stay in the folder because `portable.txt` is included).
3. Optional CLI/MCP: run `pdfcraft-cli.exe --help` from PowerShell or Command Prompt.

### Linux
1. Extract the archive:
   ```sh
   tar -xzf pdfcraft-takeoff-linux-x64.tar.gz
   cd pdfcraft-takeoff-linux-x64
   ```
2. Launch the desktop app:
   ```sh
   ./pdfcraft
   ```
3. Optional checksum check:
   ```sh
   sha256sum -c SHA256SUMS.txt
   ```

## What’s Included in `v0.23.1-takeoff.1`

Open any drawing PDF and switch to the **Measure** panel:

- **Takeoff items:** Define named, colour-coded bid items with finish/spec codes and optional wall heights (`9'-0"`, `2.7 m`). Items and assignments are stored inside the PDF (`/PCTakeoff`), so your takeoff travels with the drawings.
- **Edit & reassign in place:** Rename, recolour, or update finish codes and wall heights on existing items; reassign or toggle deductions on any selected measurement.
- **Room fill & islands:** Click inside a room to trace its inner wall faces (`measure_room`), closing doorway gaps up to a configurable width, snapping corners onto vector walls, ignoring hidden PDF layers, and detecting closed interior islands (columns, chases) to optionally deduct while hatching rooms with islands left clear.
- **Dashed deductions & per-measurement wall heights:** Deductions render with a dashed border (`/BS /S /D`) so openings stand apart from positive markups. Individual runs can override their item’s wall height (`/PCTakeoffHeight`).
- **Totals, per-sheet breakdown & spreadsheet export:** View net per-item totals (lengths, areas, wall areas, counts) over the whole document or **This page only**, paste directly into Google Sheets (**Copy for Google Sheets**), or export CSV/TSV (including per-page `by_page` rows via CLI/MCP).
- **On-sheet takeoff legend:** Click **Place legend on page** to stamp (or refresh) a colour-coded legend with net quantities directly onto the drawing.
- **Job reuse & revisions:** Save/load reusable item sets (with an option to update existing items on load), carry scales and markups onto revised drawing sets with inline page pairing and changed-line flagging, and import items from measurements created by other markup tools (with optional deduction detection).

## License

Dual-licensed under **MIT OR Apache-2.0**. Required third-party license notices are included inside each release archive (`LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`, and font/icon licenses).
