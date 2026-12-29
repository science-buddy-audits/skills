---
name: find-auditable-papers
description: >-
  Find and vet published scientific papers that are suitable for independent
  computational replication audits (open full text, complete directly
  downloadable public data, reproducible Python/R methods, and concrete
  quantitative claims), then format a ready-to-submit nomination for
  science-buddy-audits/audit-requests.
---

# Find Auditable Papers Workflow

Use this workflow to discover, vet, and nominate published scientific papers for independent computational replication audits under [`science-buddy-audits`](https://github.com/science-buddy-audits).

The goal is **high signal, zero wasted staging effort**: only nominate papers whose full text and **complete** underlying datasets are genuinely public, directly downloadable, and computationally reproducible on standard hardware.

---

## 1. Hard Eligibility Gates (Every Gate Must Pass)

Reject a candidate immediately if it fails any of the following:

1. **Open, Readable Manuscript**
   - Full text must be publicly accessible (e.g., PubMed Central / Europe PMC XML or open-access PDF, or a public preprint linked to the published study).
   - Must contain **explicit, testable quantitative claims** with concrete numbers (e.g., AUCs, hazard ratios, odds ratios, regression betas, p-values, accuracy/F1, sample sizes, subgroup counts) tied to specific tables or figures.
   - *Reject:* Purely qualitative reviews, editorials, perspectives, or protocol-only papers without quantitative results.

2. **Complete, Directly Downloadable Public Data**
   - Every dataset required to test the primary claim(s) must be downloadable via direct public URLs **without** paywalls, institutional logins, Data Use Agreements (DUAs), dbGaP controlled access, or "available from the corresponding author upon reasonable request."
   - Acceptable sources include Zenodo, Figshare, Dryad, OSF, GitHub, GEO, ArrayExpress, NHANES, TCGA / UCSC Xena, UCI, and direct journal supplementary tables.
   - **Completeness check:** Do not accept a partial starter subset if a load-bearing variable (e.g., survival time/event status, clinical covariates, batch/center IDs, or held-out validation cohort) is missing. Our audit standard forbids substituting synthetic or placeholder arrays for missing variables.
   - **Live-link check:** Actually verify that the URLs resolve and point to real data files (not 404s, HTML login walls, or empty READMEs).

3. **Reproducible Computational Methods (Commodity Compute)**
   - Core analyses must be reproducible in standard open-source **Python or R** (e.g., `numpy`, `scipy`, `pandas`, `statsmodels`, `scikit-learn`, `lifelines`, `xgboost`, `lightgbm`, `R`/`Bioconductor`).
   - Runtime and resource envelope: runnable on a single CPU machine (**<= 16 GiB RAM**, **< 1–2 hours** total compute).
   - *Reject:* Multi-GPU foundation-model pretraining, proprietary/unlicensed GUI-only software with undisclosed algorithms, or studies requiring alignment of terabyte-scale raw sequencing FASTQs when processed count/feature matrices are not public.

4. **Not Already Nominated or Audited**
   - Check open and closed issues in [`science-buddy-audits/audit-requests`](https://github.com/science-buddy-audits/audit-requests/issues) and existing repositories under [`science-buddy-audits`](https://github.com/science-buddy-audits) to avoid duplicates.

---

## 2. Prioritization & Calibration Signals

Once a paper passes all four hard gates, prioritize candidates across **both** of the following categories:

### A. High-Salience Audit Candidates
- **Impact & relevance:** High citation count, clinical/diagnostic/biomarker claims, public-health or policy impact, or papers building on a known disputed/retracted seed study or shared public cohort.
- **Testable methodological fragility patterns:**
  - Machine-learning train/test leakage (feature selection, normalization, SMOTE, or imputation done before cross-validation splits).
  - Batch, plate, center, or cohort confounding.
  - Arbitrary dichotomization or survival-cutoff optimization without out-of-sample validation.
  - Small-sample, high-dimensional biomarker models (`p >> n`) claiming unusually high AUCs (> 0.90).
  - Unadjusted confounders, multiple-testing inflation, or ambiguous sample exclusions.
- **Public author code (bonus, not required):** A linked GitHub/Zenodo repo makes exact replication vs. sensitivity stress-testing even clearer.

### B. Well-Powered Negative Controls (Equally Valuable!)
- Clean, well-powered, transparently documented studies with open data and code that are likely to **hold up** under independent re-analysis.
- Nominating strong negative controls is essential for keeping our audit pipeline calibrated (preventing false positives). Tag these nominations as `negative-control`.

---

## 3. Step-by-Step Vetting Protocol

Execute these steps for each candidate paper before writing a nomination:

1. **Discover candidates** matching the user's topic, journal, cohort, or seed-paper citation graph (using Europe PMC, PubMed Central, Semantic Scholar, OpenAlex, Zenodo, or GitHub).
2. **Deduplicate** against existing issues in `science-buddy-audits/audit-requests`.
3. **Inspect the full text** and extract:
   - Exact citation, publication year, journal, DOI, and PMCID (if available).
   - 2–4 **primary quantitative claims** with exact reported numbers, sample sizes (`N`), and the exact Table/Figure/Section where each appears.
   - The core statistical or ML method(s) used.
4. **Verify every data & code artifact**:
   - Locate all URLs from the Data Availability, Code Availability, Methods, and Supplementary Information sections.
   - Confirm each URL is publicly reachable without authentication and note file format(s) and approximate size(s).
   - Explicitly list any secondary dataset or covariate that is *not* public so reviewers know immediately whether the paper is **fully auditable** or **partially auditable** (primary claim testable, secondary claim untested).
5. **Estimate compute & dependencies**:
   - List required Python/R packages and estimated RAM/runtime.
6. **Check tone & neutrality**:
   - Describe only verifiable data availability and testable quantitative claims.
   - **Never** allege fraud, misconduct, or bad faith — frame every nomination neutrally as a candidate for independent computational verification.

---

## 4. Required Output Format

For each vetted paper, output a structured nomination block matching the [`science-buddy-audits/audit-requests`](https://github.com/science-buddy-audits/audit-requests/issues/new?template=nominate-paper.yml) issue template:

```markdown
### Paper Metadata
- **Title:** <Full paper title>
- **Authors / Year / Journal:** <First Author et al., YYYY, Journal>
- **DOI:** <https://doi.org/...>
- **Open Full-Text URL (PMCID / OA PDF):** <URL>
- **Category:** <High-salience candidate | Negative control | Seed-paper cluster>

### Primary Quantitative Claims to Test
1. **Claim 1 (Table/Fig X):** <Exact quantitative claim, metric, N, CI/p-value>
2. **Claim 2 (Table/Fig Y):** <Exact quantitative claim, metric, N, CI/p-value>

### Verified Public Data Sources
- `<filename or dataset name>` — <Direct public URL> (format, approx size, verified accessible: yes/no)
- `<supplement / metadata table>` — <Direct public URL> (format, approx size, verified accessible: yes/no)

### Public Author Code (if available)
- <GitHub / Zenodo URL, or "None provided">

### Completeness & Feasibility Check
- **All load-bearing variables present?** <Yes / Partially — explain any missing secondary variables>
- **Estimated compute:** <CPU, estimated RAM (e.g., <4 GiB), estimated runtime (e.g., <15 min)>
- **Core dependencies:** <e.g., pandas, scipy, statsmodels, scikit-learn>

### Why This Paper Is Worth Auditing
<2–4 neutral sentences explaining scientific/clinical relevance, testable methodological questions, or calibration value.>

### Attribution (Optional)
- **Nominated by:** <@github-handle or Anonymous>
```

---

## 5. Submitting the Nomination

After reviewing the vetted output with the user, submit it to **`science-buddy-audits/audit-requests`** using either:

- **Web form:** `https://github.com/science-buddy-audits/audit-requests/issues/new?template=nominate-paper.yml`
- **GitHub CLI:**
  ```bash
  gh issue create \
    --repo science-buddy-audits/audit-requests \
    --title "Audit Request: <Short Paper Title> (<First Author>, <Year>)" \
    --label "needs-triage" \
    --body-file nomination.md
  ```
  (Add `--label "negative-control"` if nominating a calibration negative control.)
