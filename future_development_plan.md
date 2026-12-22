# Future Development Plan

This document outlines a prioritized roadmap for expanding, enriching, and maintaining the personal website and portfolio for **Abdalla Alkhawaja** ([alkhawaja95.github.io](https://alkhawaja95.github.io)).

---

## Phase 1: High Priority (Complete Existing Drafts & Placeholders)

### 1. Complete the Liver Multiomics Case Study
- **Location:** [`projects/liver-single-cell-multiomics/index.qmd`](projects/liver-single-cell-multiomics/index.qmd)
- **Action items:**
  - [x] Complete the four primary sections:
    - [x] **Overview:** First-person summary integrated from the UNC Genetics publication announcement (mapping eQTLs/caQTLs across 6 cell types using single-nucleus multiomics to link variants to cardiometabolic traits).
    - [x] **My Contribution:** Specific technical ownership (QC pipelines, cluster annotation, chromatin accessibility modeling, caQTL/eQTL integration).
    - [x] **Methods & Technologies:** Key computational tools (e.g., Seurat, Signac, FastQTL, SLURM).
    - [x] **Outcome / Status:** Link to the 2026 *AJHG* publication (*Liver single-nucleus multiome profiling reveals cell-type mechanisms for cardiometabolic traits*).
  - [ ] Add relevant figures or schematic workflow diagrams in `projects/liver-single-cell-multiomics/`.
  - [x] Promote from draft:
    - [x] Rename `_index.qmd` to `index.qmd`.
    - [x] Remove `draft: true` from the YAML frontmatter.
    - [x] Update the homepage ([`index.qmd`](index.qmd)) and projects catalog ([`projects/index.qmd`](projects/index.qmd)) to link directly to this published case study.

---

## Phase 2: Professional & Academic Profile Enhancements

### 2. Add Google Scholar & ORCID to Connect Page
- **Location:** [`connect.qmd`](connect.qmd)
- **Current state:** Contains links for LinkedIn, Email, GitHub, Google Scholar, ORCID, X, and Bluesky.
- **Action items:**
  - [x] Add a **Google Scholar** card linking to the Google Scholar profile (`https://scholar.google.com/citations?user=q3C9rZ0AAAAJ&hl=en`).
  - [x] Add an **ORCID** card linking to the ORCID record (`https://orcid.org/0009-0002-9252-3724`).
  - [x] Include accessible SVGs and proper `aria-label` attributes consistent with existing cards.

### 3. Populate News & Activity
- **Location:** [`news/`](news/)
- **Current state:** Contains one post ([`news/2025-04-23-fellowship/`](news/2025-04-23-fellowship/index.qmd)).
- **Action items:**
  - [ ] Add past and upcoming conference presentations (e.g., ASHG, Biology of Genomes, Keystone Symposia) using [`news/_news-template.qmd`](news/_news-template.qmd).
  - [ ] Add publication announcements for:
    - *The American Journal of Human Genetics* (2026)
    - *Genome Research* (2025)
    - *The American Journal of Human Genetics* (2024)
  - [ ] Add academic milestones (e.g., dissertation defense announcements, departmental seminar talks).

---

## Phase 3: Broadening the Project Portfolio

### 4. Add Additional Technical Case Studies
- **Location:** [`projects/`](projects/)
- **Template:** [`projects/_case-study-template.qmd`](projects/_case-study-template.qmd)
- **Suggested Projects:**
  - [ ] **Cross-Study Liver eQTL Meta-Analysis:**
    - Detailed case study highlighting statistical genetics methods, summary statistic harmonization, colocalization, and downstream biological validation.
  - [ ] **Reproducible Computational Genomics Workflows:**
    - Showcase best practices in workflow engineering (Snakemake / Nextflow pipelines, Docker/Singularity containerization, HPC cluster job management).
  - [ ] **Open-Source Software & Utilities:**
    - Dedicated project pages or technical write-ups for any custom R packages, Python analysis scripts, or benchmarking frameworks hosted on GitHub.

---

## Phase 4: Long-Term & Dedicated Content Sections

### 5. Dedicated Publications Page
- **Location:** `publications.qmd` (and add to navigation bar in [`_quarto.yml`](_quarto.yml))
- **Scope:**
  - If the publication list exceeds 4–5 items, move beyond the 3 highlights on [`index.qmd`](index.qmd).
  - Categorize entries into **First-Author Publications**, **Collaborative Contributions**, and **Preprints / Working Papers**.
  - Include quick links to DOIs, PubMed/PMC entries, open-access PDFs, and corresponding code/data repositories.

### 6. Talks & Presentations
- **Location:** `talks.qmd` or dedicated sub-section under `projects/` or `news/`
- **Scope:**
  - Chronological archive of conference talks, invited seminars, and poster sessions.
  - Include downloadable poster PDFs or slide decks (stored in `assets/slides/` or `assets/posters/`).

### 7. Teaching, Mentorship & Service
- **Scope:**
  - Teaching Assistant appointments and guest lectures at UNC–Chapel Hill.
  - Mentoring of undergraduate and graduate rotation students in computational biology.
  - Academic service, peer review, and workshop organization.

---

## Maintenance & Release Checklist

- [ ] **Résumé Updates:** Periodically refresh [`assets/cv/abdalla-alkhawaja-resume.pdf`](assets/cv/abdalla-alkhawaja-resume.pdf) while keeping the same filename to avoid broken links.
- [ ] **Local Verification:**
  ```bash
  "$HOME/.local/bin/micromamba" run \
    --root-prefix "$HOME/.micromamba" \
    --name personal-website \
    quarto preview --host 127.0.0.1 --port 4200
  ```
- [ ] **Production Build Check:**
  ```bash
  "$HOME/.local/bin/micromamba" run \
    --root-prefix "$HOME/.micromamba" \
    --name personal-website \
    quarto render
  ```
- [ ] **Deployment:** Commits pushed to `main` will automatically trigger the GitHub Actions workflow in [`.github/workflows/publish.yml`](.github/workflows/publish.yml) to deploy to GitHub Pages.

