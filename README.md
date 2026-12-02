# Relievo for AutoCAD

**An AI agent that works inside AutoCAD.** It edits the drawings you have open, or a whole folder of closed ones,
through 470+ purpose-built tools — and anything it learns to do once can be saved and re-run with no AI at all.

AutoCAD 2021–2027 &nbsp;|&nbsp; latest release **1.0.1** &nbsp;|&nbsp;
[download](https://relievo-site.relievo.workers.dev/) &nbsp;|&nbsp; closed source

<!-- HERO GIF: "fill revision 00 on every drawing in this folder" → 20 drawings updated, 15 s -->

---

## A real job, start to finish

A user's request, from the field data: *"fill the rev table 0 · 18-11-2026 · ISSUED FOR REVIEW · JD — do it in every
drawing in this folder"*.

| Step | What the agent does | Tools it reaches for |
|---|---|---|
| 1 | looks at the selected revision block and reads its attributes | `get_selection`, `get_attributes`, `look_at` |
| 2 | adds the new revision row the way the drawing already does it | `set_attributes`, `add_line`, `run_csharp` |
| 3 | checks the result on screen before going further | `capture_sheet` |
| 4 | runs the same change over every drawing in the folder, closed ones included | `run_batch`, `batch_list_drawings` |
| 5 | saves the steps as a tool, so next time it runs with no AI | `library_save_script`, `library_run` |

The same agent checked the Wynn Al Marjan Island GRC façade's production drawing set (≈ 4,000 operations): sheet rules, rule checks and
sheet captures across every panel drawing, instead of by eye.

## What's inside (478 tools on the live server; areas below counted from 436 tool declarations)

| Area | Tools | Examples |
|---|---:|---|
| Drawing and editing | 209 | lines to splines, move / copy / mirror / scale, blocks and attributes, layers, layouts and viewports, text and dimension styles |
| 3D | 37 | boxes to tori, extrude, revolve, materials, lights |
| Discipline kits | 37 | building (walls, doors, stairs, column grids), mechanical (holes, bolt circles, gears, steel sections), P&ID |
| Agent, safety and memory | 31 | checkpoints, journal search, lessons, saved-tool library, C# with API search, token report |
| Query and select | 31 | find by any property, window / crossing / fence / polygon selection |
| Sheets | 28 | plan a sheet, choose the scale, place views, apply sheet rules, check a sheet, learn a sheet's recipe |
| Documents | 28 | open, save as, read **closed** drawings without opening them |
| Checks | 21 | drawing doctor, zero-length and duplicate entities, gaps, open polylines, standards, compare two drawings |
| Data | 9 | xrecords, hyperlinks, geolocation, data links |
| Parametric | 5 | geometric and dimensional constraints |

<details>
<summary><b>Built to be trusted on a live drawing</b></summary>

- **One undo per change.** Every tool that changes a drawing is one Ctrl+Z, and returns the handles it added, changed or removed.
- **Checkpoints.** A copy of the drawing before a big change, listed and re-openable.
- **It remembers its mistakes.** Errors carry a lesson the next time; rules you state are kept with `remember`.
- **No AI needed twice.** A job that worked is saved as a script and re-run from the library.
- **Headless batch.** A folder of drawings runs through several background AutoCADs (accoreconsole) at once, every check first, and it asks before any output would replace a file.
- **Knows its AutoCAD.** It reads a DWG's release from the file itself and says the oldest AutoCAD each tool works in.
- **Several AutoCADs, several drawings.** It always says which AutoCAD and which drawing it is working in.
</details>

<details>
<summary><b>Releases</b></summary>

| Version | Date | What changed |
|---|---|---|
| 1.0.1 | 2026-10-19 | C# and script tools work on AutoCAD 2021–2024; the chat finds Claude Code in VS Code, Cursor or Windsurf; `list_block_entities` reads inside a block |
| 1.0.0 | 2026-10 | first public release |
</details>

## Part of Relievo

Relievo also runs inside [Revit](https://github.com/arjun558064-cpu/relievo-revit),
[Rhino](https://github.com/arjun558064-cpu/relievo-rhino) and [Tekla](https://github.com/arjun558064-cpu/relievo-tekla),
on one shared platform, and can be followed from a phone with [Relievo Remote](https://github.com/arjun558064-cpu/relievo-remote-app).

---

© 2026 T.D. Arjun. All rights reserved. This repository holds documentation only; the source is private.
Built by [T.D. Arjun](https://github.com/arjun558064-cpu).
