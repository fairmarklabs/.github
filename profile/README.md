# Fairmark Labs

Fairmark Labs is an applied AI lab. We research where AI can now do real work. The packages here are part of that
work: each one was written and then attacked by AI agents until one claim held up, and each ships with a command
that lets you check that claim on your own machine.

## What every package here has

- **One claim, with a number.** A gain in speed or in correctness, measured against the real code path of a widely
  used library.
- **One command that checks it.** It prints the comparison on your machine.
- **Tests against the library or an exact reference.** A drop-in returns what the library returns, or the exact
  answer where the library's answer is off.
- **Its limits in the README.** Where it brings no gain and where it does not apply.

## Packages

| Package | What it is |
|---|---|
| [kstied](https://github.com/fairmarklabs/kstied) | Exact p-value of the two-sample Kolmogorov-Smirnov test when the data have ties. |
| [leaforder](https://github.com/fairmarklabs/leaforder) | Exact optimal leaf ordering for hierarchical clustering trees: a drop-in for `scipy.cluster.hierarchy.optimal_leaf_ordering`. |
| [surekde](https://github.com/fairmarklabs/surekde) | Kernel density estimation whose stated error bound holds at any distance from the data, with scikit-learn's normalisation. |
| [docxcell](https://github.com/fairmarklabs/docxcell) | python-docx's `table.cell(r, c)`, `row_cells` and `column_cells` with the same results, without rebuilding the whole table's cell list on every call. |
| [xlmerge](https://github.com/fairmarklabs/xlmerge) | openpyxl's cell merging without the scan over every merged range on each merge, with the same results. |
| [peakprom](https://github.com/fairmarklabs/peakprom) | `scipy.signal.peak_prominences` with the same prominences and bases, byte for byte, and much faster on long signals with a trend. |
| [knownwrong](https://github.com/fairmarklabs/knownwrong) | Audits installed numpy, scipy, scikit-learn and sympy for reproducible wrong answers, scans your code for calls to them, and carries guarded in-memory fixes. |
| [pauli_tables](https://github.com/fairmarklabs/pauli_tables) | Exact first-order Trotter commutator sums, anticommuting pair counts and per-term degrees for long lists of low-weight Pauli strings. |
| [tm_screen](https://github.com/fairmarklabs/tm_screen) | A low-resolution screen for cryo-EM 2-D template matching: the exact full-resolution score is computed only where the screen passes. |

Each README gives the measured figures and how to repeat them.

## Found a problem?

Open an issue in the package's repository. A wrong answer is the most useful report we can get: please include the
input that shows it. For a security problem, use **Report a vulnerability** on the repository's Security tab.

Everything here is under the Apache-2.0 licence.
