# Replication Package: Do Bridge Skills Add Value Beyond Frequency?

Replication code and verification manifest for:

> **Do Bridge Skills Add Value Beyond Frequency? Occupational Network Evidence for Business, Management and Technology Curricula**

## Repository Structure

```text
.
├── analysis.ipynb              # End-to-end empirical pipeline (all tables, tests, and Figure 1)
├── data/
│   └── source_manifest.json    # Official URLs, file sizes, and SHA-256 checksums
├── requirements.txt            # Pinned Python package versions
├── README.md                   # Documentation and manuscript mapping
├── LICENSE                     # MIT License (code) and third-party data attribution
└── .gitignore                  # Excludes downloaded raw data, generated outputs, and caches
```

## Setup and Reproduction

1. **Create and activate a virtual environment (Python 3.12+ recommended; verified on Python 3.14.2):**
   ```bash
   python -m venv .venv
   # On Linux / macOS:
   source .venv/bin/activate
   # On Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(`requirements.txt` pins both the empirical analysis packages and notebook execution dependencies `ipython`, `ipykernel`, `nbconvert`, and `nbformat` for self-contained reproduction across Windows, macOS, and Linux.)*

3. **Run the notebook:**
   Open `analysis.ipynb` in JupyterLab / VS Code and run all cells from top to bottom, or execute via command line:
   ```bash
   python -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 analysis.ipynb
   ```
   - On first run, `acquire_sources()` automatically downloads `onet_24_3.zip` (O\*NET 24.3) and `aioe.xlsx` (Felten et al., 2021, Appendix A) into `data/raw/` and strictly verifies both files against the SHA-256 hashes in `data/source_manifest.json`.
   - All intermediate CSV tables and `null_tests.png` (Figure 1) are written to `outputs/`.
   - **Fixed random seed:** `20261010`.
   - **Estimated runtime:** approximately **9–10 minutes** on a standard desktop CPU (primarily driven by the 999 full-search Curveball null randomizations in Section 3 and 10×5-fold stratified cross-validation in Section 6).

## Mapping Between Notebook and Manuscript

| Notebook Section | Analytical Scope | Manuscript Section | Tables / Figures |
| :--- | :--- | :--- | :--- |
| **1. Environment & Source Verification** | Seed setup, package logging, SHA-256 download check | Section 3.1 | — |
| **2. O\*NET 24.3 & AIOE Matching** | Importance (`IM`) aggregation to 774 six-digit SOCs × 35 skills | Section 3.1 | — |
| **3. Bipartite Network & H1** | Incidence matrix (`IM >= 3.0`), Barber modularity, Table 1, 999 Curveball nulls, 20-seed audit | Sections 4.1 & 5.1 | **Table 1**, **Figure 1 (left)** |
| **4. Global Bridge Skill Ranking** | Binary participation $P_{\text{link},s}$, projected cosine betweenness, composite bridge score | Sections 4.2 & 5.2 | **Table 2** |
| **5. Spatial Autocorrelation (H2) & Job Zone** | Occupation cosine graph (`k=10`), Moran's $I$ permutations, $k$/threshold sensitivity, Job Zone checks | Sections 4.3 & 5.3 | **Figure 1 (right)** |
| **6. Held-Out Cross-Validation & H3** | 10×5-fold SOC-stratified CV, 5 selection rules (`k=3, 5, 10`), cluster/stratified bootstraps, Holm correction, 83-occupation saturation check | Sections 4.4 & 5.4 | **Table 3** |
| **7. Target Subset (SOC 11, 13, 15) & RQ5** | Frequency-first shortlist with $P_w$ tie-breaking, lift vs. 691 occupations, AIOE context, top-20 pure-$P_w$ comparison | Sections 3.2, 4.5 & 5.5 | **Table 4** |
| **8. Automated Reproducibility Verification** | End-to-end assertions of all output files, Tables 1–4, H1–H3, Job Zone, and RQ5 metrics (`reproducibility_check.json`) | All empirical sections | — |

## Reproducibility Notes

1. **Table 4 Community Partition:** Weighted community participation ($P_w$) in Table 4 is computed across the 3 global communities restricted to the 83 target occupations in SOC 11, 13, and 15 (community sizes `16, 64, 3`; analytical uniform-rating baseline $P_w^0 = 0.3670$). Re-estimating communities directly on the 83-occupation submatrix yields community sizes `36, 29, 18` ($P_w^0 = 0.6428$), while leaving the five leading candidate skills completely unchanged.
2. **20-Seed Partition Stability Mean ARI:** Across 20 independently seeded reruns of the full community search, the exact mean Adjusted Rand Index is `0.9945` (`0.994` when rounded to three decimal places; reported as `0.995` in Section 5.1 of the manuscript).
3. **Skill-Level AIOE Dispersion:** Both `mean_aioe` and `sd_aioe` across linked occupations are computed for all 35 skills and exported to `outputs/skill_ranking.csv` (Table 2 in the manuscript displays `Mean AIOE`).
