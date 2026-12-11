---
name: file-organizer
description: Tidy up folders on the user's own computer through DeskTraverse — sort Downloads or the Desktop into folders by type or date, rename many files to a pattern, find duplicates and old files, and archive or move them — always showing the plan first and keeping every change reversible with undo. Use this whenever the user says their Downloads, Desktop or Documents is a mess, wants files sorted, renamed, deduplicated, archived or cleaned up, or asks "organise my files", even if they only describe the folder.
---

# Organising files on the user's computer

Plan, show, then move. Most damage in file cleanups comes from moving or deleting before the user saw the list.

## 1. Look at the folder

- `list_directory` on the folder the user named (use `depth: 1` or `2`; very large folders are better read with a `run_code` script that groups files by extension and month and prints counts and sizes).
- For duplicates, compare size first and then a hash of the content with `run_code` (for example Python `hashlib`); same name does not mean same file.
- Note files that may be in use or important: open documents, files changed today, anything in a folder that looks like a project (`.git`, `package.json`), password managers or keys. Leave these alone unless the user insists.

## 2. Propose a plan

Write the plan as a short table the user can read in ten seconds:

| Action | Files | Example | Size |
| --- | --- | --- | --- |
| Move to `Downloads\Installers` | 23 `.exe`, `.msi` | `setup-zoom.exe` | 2.1 GB |
| Move to `Downloads\Documents\2026` | 41 `.pdf`, `.docx` | `invoice-0412.pdf` | 180 MB |
| Rename to `YYYY-MM-DD name.ext` | 112 photos | `IMG_2041.jpg → 2026-08-14 IMG_2041.jpg` | — |
| Duplicates to `_to_delete` | 9 | `report (1).pdf` | 64 MB |

Sensible defaults when the user gives no rules: folders by type (Documents, Images, Videos, Audio, Archives, Installers, Other), dates in `YYYY-MM-DD` so names sort correctly, and nothing deleted, only moved to a `_to_delete` folder in the same place.

Wait for a yes (or changes to the plan) before touching anything.

## 3. Carry it out

- Use `create_directory` and `move_file` for the moves and renames. These are recorded, so the whole run can be reversed with `undo_session_changes`. Bulk moves through shell commands or scripts are not recorded; prefer the file tools, and for hundreds of files tell the user it will take a moment.
- Never overwrite: if the target name exists, add ` (2)` or ask.
- Stop and report if something unexpected appears (permission denied, a file in use, a path outside `allowedDirectories`).
- Deleting is the user's step: leave the `_to_delete` folder for them to check and empty, or delete it only after they confirm the exact list.

## 4. Report

Say what was moved and renamed (counts per folder), what was left alone and why, how much space the `_to_delete` folder holds, and that `undo_session_changes` restores everything from this session. Offer `open_item` to open the tidied folder.
