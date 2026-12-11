---
name: excel-and-reports
description: Analyse Excel, CSV and old .xls files that sit on the user's own computer, answer questions about the numbers, update cells, and turn the result into a new workbook or a PDF report saved next to the data, through DeskTraverse. Use this whenever the user mentions a spreadsheet, invoice list, sales export, bank statement, CSV, budget or "the file in my Downloads/Documents" and wants totals, comparisons, a cleaned-up copy, a chart-like summary or a report, even if they don't say Excel.
---

# Excel, CSV and reports on the user's computer

The data stays on the user's computer. Read it there, compute there with `run_code`, and write results back there. Only the numbers you need go into the chat.

## 1. Find and look at the file

- Unknown location: `start_search` with `searchType: "files"` and a `pattern` such as `*.xlsx`, starting in the folder the user named (Downloads, Documents, Desktop). Several matches: list them with dates and ask which one.
- First look: `read_file` on the workbook. It shows sheets as tables with column letters and row numbers; use `sheet` for another sheet and `offset`/`length` for long sheets. For `.csv` it shows the text.
- `get_file_info` lists the sheets and their size before you read a large workbook.
- Old Excel 97–2003 files (`.xls`) can be read and searched but not changed. To change one, write a new `.xlsx` next to it and say so.

Before calculating, state in one line what you understood: which sheet, which columns hold what, which rows are headers or totals. Ask only if it is genuinely ambiguous.

## 2. Calculate with run_code, not in your head

Arithmetic on more than a handful of cells belongs in a program. `run_code` runs Python, Node.js, PowerShell, bash or R from memory and returns the output; nothing is left on disk.

- Check what exists first. pandas and openpyxl are often missing even when Python is installed, and installing packages changes the user's computer, so ask before `pip install`. Without them: for an .xlsx, read the sheet with `read_file` and compute on those values, or use the standard library (`csv`; `zipfile` plus `xml.etree` for .xlsx); on Windows PowerShell works too (`Import-Csv`, `Group-Object`, `Measure-Object`).
- Use absolute paths, and raw strings in Python for Windows paths (`r"C:\Users\Anna\Downloads\sales.xlsx"`).
- Print compact results: totals, a small table, the rows that look wrong. Do not print whole sheets.
- If the computer has `allowedCommands` set and the interpreter is not on it, `run_code` is refused. Say which program is missing from the list instead of trying another way.

Typical questions: totals per month, customer or category; top and bottom N; year-over-year change; duplicates and missing values; matching two files (for example invoices against a bank statement).

## 3. Write the results back

- A few cells in an existing .xlsx: `edit_block` with `range` set to the top-left cell (for example `"F2"`), optionally `sheet`, and `new_string` as a JSON 2D array of values (`[[120],[95.5],["=SUM(F2:F3)"]]`). The rest of the workbook stays as it is.
- A new workbook or a cleaned copy: `write_file` to a path ending in `.xlsx`, with JSON content — a 2D array of rows, or `{"Sheet name": rows}` for several sheets; a text value starting with `=` becomes a formula (`"=SUM(B2:B13)"`). This needs no Python libraries, so it is the default; let `run_code` print the computed rows as JSON and pass them on. Save next to the original under a new name, such as `sales-2026-summary.xlsx`. Never overwrite the user's original unless they asked; if they did, mention that `undo_session_changes` can restore it.
- A CSV: `write_file`.

## 4. A report as PDF

Use `write_pdf` with `format: "html"`. It is printed by Edge or Chrome on the computer, so tables, colours and fonts look right. The page cannot load other files or web addresses, so:

- put charts in as inline `<svg>` (bars and lines are easy to draw from the computed numbers);
- put a logo in as a `data:` URL, after reading it with `run_code` (base64);
- keep styles in a `<style>` block.

Without Edge or Chrome on the computer, use the Markdown format of `write_pdf` instead (headings, paragraphs, lists).

A good one-page report has a title with the period, three to five key numbers, one table, one small chart and a short note on anything odd you found. Save it next to the data and offer `open_item` to open it, or `share_file` for a download link.

## 5. Tell the user what you did

Give the answer first (the number or the finding), then where the files are, then any assumption that changes the result (for example "rows with an empty date were left out").
