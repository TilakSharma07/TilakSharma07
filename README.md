## Tilak Sharma

M.Sc. Botany (University of Kota) — plant biology background, applied to reproducible
sequence analysis. I build small tools that produce a defensible answer, not a notebook
that runs once. Upstream: measured defect reports against nf-core/tools (1,893 channel
elements audited, 513 recoverable), Galaxy training-material, and EDAM — each with a
patch and tests, not just a bug report.

### What I ship

**[inha-tb](https://github.com/TilakSharma07/inha-tb)** —
QSAR and docking against *M. tuberculosis* InhA, built so the headline number is
the honest one. 2,107 curated ChEMBL records, 1,417 unique molecules. A random
train/test split overstates ROC-AUC by 0.069–0.119 because Bemis–Murcko
scaffolds sit on both sides of it, so every number outside the full table is the
scaffold-split one: 0.841, against 0.911 random. Docking is reported as the
weaker method it turned out to be, after redocking the co-crystallised ligand
into 4TZK reproduced its pose to 0.23 Å RMSD.

**[16s-amplicon-report](https://github.com/TilakSharma07/16s-amplicon-report)** —
16S amplicon analysis that refuses to write a report when its own checks fail.
81 validation checks run before any output is produced: read counts must
reconcile, relative abundances must sum to one, corrected p-values must not fall
below their raw values. At three samples per group it computes that no result can
reach padj < 0.05 for any arrangement of the data, warns, and marks the detection
check skipped rather than reporting a false null. 142 tests, CI on Python
3.9/3.11/3.12.

**[scRNAseq-PBMC-Analysis](https://github.com/TilakSharma07/scRNAseq-PBMC-Analysis)** —
single-cell atlas of COVID-19, influenza and healthy PBMCs (GSE149689, 20
donors). QC thresholds derived from the data by median + 3 MAD rather than the
customary fixed 5%; composition tested per donor, not per cell, because a
cell-level test on 11,000 cells returns implausible p-values for any difference.
Borderline cluster labels are reported with their margin over the runner-up.

**[RNA-Seq-Differential-Expression](https://github.com/TilakSharma07/RNA-Seq-Differential-Expression)** —
bulk DE on COVID-19 PBMCs (GSE152418) with DESeq2 and Reactome
over-representation. 1,141 DE genes, 203 enriched pathways. IFI27 acts as a
positive control: the run halts if it is not significantly up, so a contrast
specified backwards cannot silently reach the README.

**[plant-gene-family](https://github.com/TilakSharma07/plant-gene-family)** —
gene family characterization from NCBI in one command. Membership verified from
domain annotation rather than BLAST hits; every dropped sequence appears in an
exclusion table with its reason. Recovers 72 WRKY genes in *Arabidopsis*, matching
the accepted family size, and 101 in rice, inside the published 100–125 range.
71 tests, offline CI.

**[nf-fastq-qc](https://github.com/TilakSharma07/nf-fastq-qc)** — Nextflow DSL2
FASTQ QC with a hard validation gate: a failing sample stops the run instead of
flowing downstream unnoticed. 42 tests, and CI verifies the gate actually fires
rather than just that the pipeline runs.

### Working on

RNA-seq and scRNA-seq analysis · Nextflow pipelines · computational drug discovery (QSAR, docking) · member of the [nf-core](https://nf-co.re) community.

### Available for freelance and contract bioinformatics work

tilaksharma273@gmail.com

---

Full portfolio with methods and figures: https://TilakSharma07.github.io
