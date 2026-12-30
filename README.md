# ARGUS-GUIDE

Welcome to **ARGUS-GUIDE** — the beginner-friendly starting point for contributing to the **ARGUS Initiative**, a zero-server genomic surveillance ecosystem covering all **7 ESKAPEE pathogens** (*Enterococcus faecium*, *Staphylococcus aureus*, *Klebsiella pneumoniae*, *Acinetobacter baumannii*, *Pseudomonas aeruginosa*, *Enterobacter* spp., and *Escherichia coli*).

Whether you are a student, junior software developer, data enthusiast, or early-career bioinformatician, **you do not need to be an expert to contribute here.** This guide breaks down **what** each piece does, **where** the code lives, and **how** you can make your first stress-free contribution.

---

## 🧭 What Is the ARGUS Ecosystem?

ARGUS provides fast, open, reproducible surveillance across **1M+ public bacterial genomes** without relying on heavy backend servers. Every pathogen in the suite shares a unified 3-layer architecture:

1. **Automated Typing & Curation Pipelines** — Standardize messy public metadata (NCBI BioSample) and run reproducible typing (MLST, AMR, virulence, plasmids, species-specific schemes).
2. **Static Web Portals (`*-db.org`)** — Fast, zero-server web interfaces for exploring global surveillance data in the browser.
3. **Python CLI & Data Packages (`*-cli` / `*-fsspec`)** — Lightweight offline command-line tools and direct `pandas` streaming libraries.

### The 7 ESKAPEE Pathogens & Repositories

| Pathogen | Platform | Web Portal | CLI / Data Repositories |
| :--- | :--- | :--- | :--- |
| *Staphylococcus aureus* | **SAURUS** | [saurus-db.org](https://saurus-db.org) | [`saurus-cli`](https://github.com) · `saurus-fsspec` |
| *Escherichia coli* | **ECLIPSE** | Web Portal | `eclipse-cli` · `argus-fsspec` |
| *Klebsiella pneumoniae* | **KLEOS** | Web Portal | `kleos-cli` · `argus-fsspec` |
| *Acinetobacter baumannii* | **ABYSS** | Web Portal | `abyss-cli` · `argus-fsspec` |
| *Pseudomonas aeruginosa* | **PSEUDA** | Web Portal | `pseuda-cli` · `argus-fsspec` |
| *Enterococcus faecium* | **EMPIRE** | Web Portal | `empire-cli` · `argus-fsspec` |
| *Enterobacter* spp. | **ENTROPY** | Web Portal | `entropy-cli` · `argus-fsspec` |

*(Shared core pipeline code and data bundles live in [`argus-code`](https://github.com) and [`argus-data`](https://github.com).)*

---

## 🛠️ Where Can You Help? (Pick Your Track)

You don't need to understand the entire codebase. Pick **one** area that matches your skills:

* **📚 Track 1: Documentation & Tutorials (Zero Coding Required)**
  * Fix typos, clarify README steps, or write short "How I queried X" examples.
  * Test installation instructions on Windows, macOS, or Linux and report anything confusing.
* **🧹 Track 2: Metadata Standardization & Data QA (Beginner Python / Pandas)**
  * Help map messy country names, isolation sources, or host labels from raw BioSample text into clean, standardized categories.
  * Spot edge cases or missing fields in release bundles.
* **💻 Track 3: CLI & Python Packaging (Python Developers)**
  * Improve CLI error messages, progress bars, unit tests, or `fsspec` dataframe helpers.
* **🌐 Track 4: Web UI & Data Visualization (HTML / JS / Frontend)**
  * Improve table filters, mobile responsiveness, chart clarity, or accessibility across the 7 static web portals.
* **🧬 Track 5: Bioinformatics Pipelines (Nextflow / Snakemake / Bash)**
  * Help benchmark typing tools, update reference databases, or optimize genome clustering workflows.

---

## 🚀 How to Make Your First Contribution (In 4 Simple Steps)

1. **Say hello first:** Open an Issue in this repo (or comment on an existing `good first issue`) to tell us what you'd like to try. No formal proposal needed!
2. **Fork & clone:** Fork the target repository to your GitHub account and clone it locally.
3. **Keep changes small:** One fix, one doc improvement, or one test per Pull Request makes reviewing fast and painless.
4. **Open a Pull Request:** Describe what you changed in plain language—we will help you get it across the finish line.

---

## 🗺️ Planned Docs Roadmap (Coming Soon)

- [ ] `01-architecture-overview.md` — How raw NCBI genomes become static web & CLI releases
- [ ] `02-local-setup.md` — Setting up Python, `saurus-cli`, and test datasets in 5 minutes
- [ ] `03-metadata-cleaning-rules.md` — How BioSample standardization works and how to add mapping rules
- [ ] `04-good-first-tasks.md` — Copy-paste starter tasks for devs, students, and bioinformaticians

---

## 🤝 Code of Conduct & Support

Everyone is welcome here—especially first-time open-source contributors and students across Africa and worldwide. Stuck on a step? Open a **Question** issue in `ARGUS-GUIDE` and ask away.
