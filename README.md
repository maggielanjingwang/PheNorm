# PheNorm

- `summary_charts.html`: charts page of the 2026-11-17 validation run of PheNorm on 7 phenotypes (MIMIC-IV discharge summaries, MIPA chart-review labels).
- `comparison.html`: comparison of all methods and versions (PheNorm, PheNorm-ONCE, KOMAP, ICD rules) on the same 7 phenotypes against the MIPA labels, after the 2026-12-04 code review; with the error categories from a blinded re-reading of the notes, and the keywords and features each method reads.
- The pages hold aggregate results only (counts, metrics, curves); no patient-level data and no note text.

## How to open the pages

GitHub shows an `.html` file as source code, not as a web page. Use one of these:

1. **GitHub Pages link** (recommended; needs a one-time setting):
   - In this repository, go to **Settings → Pages**.
   - Under "Build and deployment", set **Source** to "Deploy from a branch", choose branch **main** and folder **/ (root)**, then **Save**.
   - After about a minute the pages are at: https://maggielanjingwang.github.io/PheNorm/summary_charts.html and https://maggielanjingwang.github.io/PheNorm/comparison.html
2. **Preview link** (no setting needed):
   - https://htmlpreview.github.io/?https://github.com/maggielanjingwang/PheNorm/blob/main/summary_charts.html
   - https://htmlpreview.github.io/?https://github.com/maggielanjingwang/PheNorm/blob/main/comparison.html
3. **On your computer**:
   - Click the page's file above, then the download button ("Download raw file"), and open the downloaded file in a web browser.

- The pages need an internet connection for their fonts; everything else is inside each file.
