# SheetContract

Check XLSX data against a versioned contract and report failures with cell addresses. Run it in Claude Code or directly from the terminal. The tool reads local files and writes a JSON report to stdout.

## At a glance

| Input | Output | Best for |
|---|---|---|
| XLSX + JSON contract | Cell-specific JSON findings | Repeatable spreadsheet validation |

```mermaid
flowchart LR
 A[Workbook] --> C[Validate saved values]
 B[JSON contract] --> C
 C --> D[Cell-level findings]
```

## Example impact

The documented example contains three findings. Assuming an unchecked workbook is passed onward without review, and an operator reviews every reported finding when using the plugin:

```text
Known findings left unreviewed (lower is better)
Without checks   ███  3
With review           0
```

This is a fixture-based scenario, not a measured benchmark. SheetContract reports errors rather than fixing them. A careful manual review can also reach zero.


## Install

Use Python 3.10 or newer. Install the commands into a virtual environment and keep that environment active when starting Claude Code. You can also use `pipx install .` for a persistent command on your PATH.

```sh
git clone https://github.com/traceforge-lab/sheet-contract.git
cd sheet-contract
python -m pip install .
```

In Claude Code, add the GitHub marketplace and install the plugin.

```text
/plugin marketplace add traceforge-lab/sheet-contract
/plugin install sheet-contract@traceforge-sheet-contract
/reload-plugins
```

For a local checkout or extracted archive, install the Python package from its root and use `/plugin marketplace add ./` from the same directory.

Then run `/sheet-contract:check` and provide the local file paths.

## Example

```sh
python examples/make_workbook.py inventory-demo.xlsx
sheet-contract inventory-demo.xlsx examples/inventory.json
```

The example reports a duplicate at `A3`, an out-of-range quantity at `B3`, and a mismatch at `B5`. Commit the JSON contract alongside the process that produces or reviews the workbook.

- Set `sheet` to the exact worksheet name and use explicit single-column ranges such as `A2:A4`.
- `unique` requires each value to be present and distinct.
- `between` requires numeric cells between `min` and `max`, inclusive.
- `sum_equals` compares the range sum with the cell in `total`. Set `tolerance` if rounding is expected. The default tolerance is zero.

SheetContract uses the values saved in the workbook. For calculated cells, recalculate and save the workbook in Excel or LibreOffice first. A formula with no cached numeric value in a numeric rule produces a finding.

The command returns 0 for a clean result, 1 for findings, and 2 for input or configuration errors. Redirect stdout to keep a JSON report.

## Contribute

Open an issue with a minimal, synthetic example if you encounter a format or rule the tool should handle. For a pull request, include a regression test and run `python -m unittest discover -s tests -v`. Use `claude plugin validate .` to verify the marketplace metadata.

MIT licensed.
