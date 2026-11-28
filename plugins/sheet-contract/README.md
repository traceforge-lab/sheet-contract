# SheetContract

Check a local Excel workbook against business rules kept in a JSON file. The report points to the cells that contain duplicate references, out-of-range quantities, or totals that differ from their source rows. Install the Python command from the repository with `python -m pip install .`, then run `/sheet-contract:check` with the workbook and contract.

Install the plugin in Claude Code.

```text
/plugin marketplace add traceforge-lab/sheet-contract
/plugin install sheet-contract@traceforge-sheet-contract
```
