<!-- traceforge:header:start -->
<p align="center"><img src=".github/assets/banner.svg" alt="SheetContract: Checks XLSX data against a versioned contract and reports every failure with its cell address." width="100%"></p>

<p align="center">
  <a href="https://github.com/traceforge-lab/sheet-contract/actions/workflows/ci.yml"><img src="https://github.com/traceforge-lab/sheet-contract/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <a href="#install"><img src="https://img.shields.io/badge/Claude%20Code-plugin-D97757?logo=claude&logoColor=white" alt="Claude Code plugin"></a>
</p>

<p align="center"><a href="#install">Install</a> · <a href="#example">Example</a> · <a href="#support">Support</a></p>
<!-- traceforge:header:end -->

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

## Results on the example

![Grid of the example workbook: A3 breaks unique (duplicate A01), B3 breaks between (-3), B5 breaks sum_equals (99 instead of 10); every other cell passes](docs/findings.svg)

Three cells break the contract: a duplicate SKU in A3, a negative quantity in B3, and a total in B5 that does not match the sum of B2:B4. Every finding carries its cell address, so it can be fixed at the source. SheetContract reports; it never changes the workbook.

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

`python docs/make_charts.py` reruns the example and rebuilds the figure in `docs/`. Open an issue with a minimal, synthetic example if you encounter a format or rule the tool should handle. For a pull request, include a regression test and run `python -m unittest discover -s tests -v`. Use `claude plugin validate .` to verify the marketplace metadata.

<!-- traceforge:footer:start -->

## Project layout

| Path | Contents |
| --- | --- |
| [`.claude-plugin/`](.claude-plugin) | Claude Code marketplace manifest |
| [`.github/`](.github) | CI workflows, issue and pull request templates |
| [`docs/`](docs) | Guides, README figures and the script that rebuilds them |
| [`examples/`](examples) | Runnable examples and fixtures used in this README |
| [`plugins/sheet-contract/`](plugins/sheet-contract) | Claude Code plugin: manifest, skills, and its README |
| [`src/`](src) | Library and command-line source |
| [`tests/`](tests) | Test suite |
| [`pyproject.toml`](pyproject.toml) | Python package metadata |

## Support

Questions, bugs and ideas are welcome in English or Portuguese.

- 🐞 [Report a bug or request a feature](https://github.com/traceforge-lab/sheet-contract/issues/new/choose)
- 🤝 [Contributing guide](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md)
- 🔒 [Security policy](SECURITY.md). Report vulnerabilities privately; never in a public issue.

## More from TraceForge Lab

| Project | What it does |
| --- | --- |
| [**ImportPreview**](https://github.com/traceforge-lab/import-preview) | Previews inserts, updates, duplicate keys and ambiguous dates before you import a CSV. |
| [**UpgradeReplay**](https://github.com/traceforge-lab/upgrade-replay) | Replays an upgrade on data created by the previous version and compares the business results. |
| [**ProofGate**](https://github.com/traceforge-lab/proof-gate) | Stops Claude Code from claiming tests pass or a bug is fixed unless a check ran after the last edit and succeeded. |
| [**VerifyStamp**](https://github.com/traceforge-lab/verify-stamp) | Shows which verification results still apply to the code in your Git worktree, and marks the rest stale. |
| [**SourceLedger**](https://github.com/traceforge-lab/source-ledger) | Keeps each claim tied to its source file, page and excerpt, and lists the claims to review when a source changes. |

→ [All TraceForge Lab projects](https://github.com/traceforge-lab)

## License

Released under the [MIT](LICENSE) license.

---

<p align="center"><sub>Maintained by <a href="https://github.com/traceforge-lab">TraceForge Lab</a> · SheetContract</sub></p>
<!-- traceforge:footer:end -->
