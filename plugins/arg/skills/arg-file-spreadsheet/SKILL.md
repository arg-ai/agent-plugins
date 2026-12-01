---
name: arg-file-spreadsheet
version: "1.0.0"
description: Build and change Excel workbooks (.xlsx/.xlsm) - models, forecasts, budgets, reports, registers, reconciliations, and filling in a user's template. Covers keeping numbers live as formulas over labelled inputs, editing a workbook in place without losing its layout, charts or formulas, reading big or odd workbooks, and checking the numbers before you report them. Load before creating, filling or changing any .xlsx or .xlsm, or before building a model, forecast, budget, reconciliation or report that the user wants as a workbook.
---

# Excel workbooks

Two rules decide most outcomes:

1. **Change what the user has; don't replace it.** If they gave you a workbook or a template, the deliverable is that file with your changes in it: same sheets, same layout, same header row, same styles. Rebuilding it from scratch is the most common reason users reject a workbook.
2. **Calculated numbers are formulas.** Every figure you work out goes in as a formula over labelled inputs, so the user can change an assumption and see the result move.

## Pick the format

| The user wants                                                                                                           | Make                                                                      |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| A list, a dataset, a table to sort or filter                                                                             | `.csv` (text, opens in Arg's table editor)                                |
| "Excel", a named or attached `.xlsx`/`.xlsm`, or a model, forecast, budget or multi-sheet report they want as a workbook | `.xlsx`; an `.xlsm` they gave you stays `.xlsm`                           |
| A file to upload into another system (CRM, ERP, importer)                                                                | that system's template, exactly (see "Files that feed another system")    |
| More than 40,000 rows on a sheet (Arg's sheet editor stops recalculating the whole workbook past that)                   | `.csv` for the rows, plus a small `.xlsx` summary if they asked for Excel |

## Pick the library

| Job                                 | Use                                                                                                    | Never                                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| New workbook                        | `xlsxwriter`                                                                                           | `pandas.to_excel` for anything but a raw data sheet: values only, no formulas or formats, and it replaces any sheet with the same name |
| Fill or change an existing workbook | `openpyxl.load_workbook(path)`, edit only the cells you need                                           | `load_workbook(path, data_only=True)` then `save`: every formula becomes its last cached value                                         |
| Read a large workbook               | `load_workbook(path, read_only=True, data_only=True)` and one pass of `ws.iter_rows(values_only=True)` | `ws.cell(r, c)` lookups in `read_only` mode: each one rescans the sheet                                                                |
| Read numbers a formula produces     | the `formulas` package (below)                                                                         | trusting cached values: blank or 0 in files `xlsxwriter`/`openpyxl` wrote, stale in files you edited                                   |
| Change an `.xlsm`                   | `load_workbook(path, keep_vba=True)`, saved back to a `.xlsm` path                                     | saving without `keep_vba` (the macros are gone) or under `.xlsx` (Excel refuses a macro workbook with that extension)                  |

In `read_only` mode, `iter_rows()` returns `EmptyCell` objects (no `.row` or `.coordinate`) for blank cells, and `iter_rows(values_only=True)` can return short or empty tuples on sheets that don't record their size. Pad each row to the header's length before indexing it.

## Work that survives the sandbox

The sandbox forgets: `/tmp`, installed packages and your working directory are gone after about 10 idle minutes, often between the user's messages.

- For a workbook you build with code, save the build script in the workspace next to the workbook (for example `budget/build_budget.py`) and regenerate from it. A script in `/tmp` is lost; a rebuild from memory drifts.
- Write the finished workbook straight to its workspace path, or copy it there with `shutil.copyfile`. `os.replace`/`os.rename` from `/tmp` into the workspace fail (different filesystems), and `sed -i` doesn't work on workspace files.
- Never hide errors with `2>/dev/null` or a bare `except: pass`. A silent failure becomes a wrong file.

## Fill in or change an existing workbook

1. **Look first.** Print sheet names, each sheet's used range, merged ranges, the header row and the formulas near what you will touch. Find the header row by its text, not by assuming row 1.
2. **Map columns by header name,** never by position. Normalise names (case, spaces, underscores) and match the source columns to the template's. If a template column has no source, leave it empty and say so; if a source column has no home, ask or mention it.
3. **Write values into the existing grid.** Start on the first empty row under the header. Keep title rows, merged cells, column widths, styles, data validation and other sheets. Write only to the top-left cell of a merged range. Add nothing the template doesn't already have: no extra sheets, columns, total rows or check cells. A template is often re-imported somewhere, and a stray `Total` row becomes a bad record. Put your checks in your reply instead.
4. **Match types.** Dates go in as `datetime.date` with a date format, numbers as numbers, IDs with leading zeros as text. Copy the number format and font of the row above onto new rows: `cell.number_format = above.number_format` and `cell.font = copy(above.font)` (`from copy import copy`; assigning a style object directly raises `TypeError`).
5. **Inserting rows or columns:** `insert_rows`/`insert_cols` do **not** update formulas, chart ranges, defined names, conditional formats or validation. After an insert, or when you append past the end of a range, extend every formula and chart series that should include the new cells:

   ```python
   import re
   def grow(ref, last_row):          # "Sales!$B$2:$B$6" -> "Sales!$B$2:$B$7"
       return re.sub(r"(\$?[A-Z]+\$?)\d+$", lambda m: f"{m.group(1)}{last_row}", ref)
   for chart in ws._charts:
       for s in chart.series:          # bar, column, line, area, pie; scatter uses s.xVal / s.yVal
           for ref in (s.val, s.cat):
               if ref is None:
                   continue
               for r in (ref.numRef, getattr(ref, "strRef", None)):
                   if r is not None:
                       r.f = grow(r.f, last_row)
                       if hasattr(r, "numCache"): r.numCache = None   # stale cached points
                       if hasattr(r, "strCache"): r.strCache = None
   ```

6. **Check nothing else moved.** Before saving, record the zip's parts (`zipfile.ZipFile(path).namelist()`: `xl/charts/`, `xl/drawings/`, `xl/pivotTables/`, `xl/comments`, `xl/vbaProject.bin`) and the values of every sheet you didn't mean to touch. After saving, compare. If something you didn't intend changed or vanished, fix it or tell the user before handing the file back.
7. **Save to a new name** when the user hasn't asked you to overwrite (`register.xlsx` from `template.xlsx`), and read nothing while a save is in progress.

## Build a new model

1. **Inputs** sheet: one labelled row per assumption (label, value, unit). Every hard-coded number the model uses lives here, in a blue font (`#0000FF`) so the user can see what they may change.
2. **Calculation** sheet(s): time on one axis. Each cell is a formula that refers to Inputs with absolute references (`Inputs!$B$3`) and to earlier cells with relative ones. No number appears inside a formula except 0, 1, 12 or 100.
3. **Summary** sheet: totals, yearly roll-ups and the figures the user asked about, each a formula over the calculation sheet.

A report built from data follows the same rule: raw rows on a **Data** sheet, the summary as `SUMIFS`/`COUNTIFS` over it.

Formula syntax that works everywhere, including Arg's sheet editor:

- Plain bounded ranges (`Data!$D$2:$D$241`). No structured table references (`Table1[Amount]`): Arg's editor shows `#ERROR!`.
- `SUM` only over numeric columns. A total under a text or ID column is wrong; leave that cell blank.
- Sheet names with spaces quoted: `='Cost centres'!B4`.

## Format it like a finished file

- A number format on every numeric cell: `$#,##0` / `$#,##0.00` money, `0.0%` rates, `#,##0` counts, dates as `yyyy-mm-dd` or `mmm yyyy`.
- Bold header row, `freeze_panes` below it, column widths that fit.
- Totals bold with a top border; input cells blue; sheets named for what they hold.

## Check the numbers before you report them

```python
import subprocess, sys
try:
    import formulas
except ImportError:
    subprocess.run([sys.executable, "-m", "pip", "install", "-q", "formulas"], check=True)
    import formulas
xl = formulas.ExcelModel().loads("model.xlsx").finish()
sol = xl.calculate()   # keys: "'[model.xlsx]SUMMARY'!B4" (sheet names upper-case)
val = lambda k: sol[k].value[0, 0]
cells = {k: v.value[0, 0] for k, v in sol.items() if "!" in k and ":" not in k and hasattr(v, "value")}
# Liveness: change one input and confirm the output moves
sol2 = xl.calculate(inputs={"'[model.xlsx]INPUTS'!B2": 59})
```

Before you reply:

- No cell evaluates to `#REF!`, `#DIV/0!`, `#NAME?`, `#VALUE!` or `#N/A`. `formulas` cannot evaluate everything Excel can: `SUBTOTAL` comes back `#NAME?` and some whole-column lookups (`INDEX(F:F, 13)`) `#VALUE!`, even when they are correct. If an error traces to one of those, the checker is wrong, not the workbook; prefer bounded ranges anyway.
- Parts add up: subtotals equal the total, a reconciliation's unexplained difference is 0, row counts match the source. In a workbook you designed, put the check in as a labelled cell; in the user's template, report it in your reply.
- Every number in your reply is one you read from the recalculated file.

## Files that feed another system

An upload file for a CRM or importer overwrites live data, so treat blanks as instructions.

- Use the system's template and exact column names.
- Include only the columns you mean to change. A blank cell can wipe the value already stored there.
- Say how many rows you dropped and why, and keep them in a separate sheet or file.

## Reconciliations

Match on the most specific shared key (reference, then date plus amount). Put **Matched**, **Only in A** and **Only in B** on separate sheets or blocks. End with a check block: total A, total B, the difference, each side's unmatched sum, and an **Unexplained** formula that should read 0. Say in your reply what the difference is and what explains it.
