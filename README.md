## Tilak Sharma

M.Sc. Botany (University of Kota) — plant biology background, applied to reproducible
sequence analysis. I build small tools that produce a defensible answer, not a notebook
that runs once. Upstream: measured defect reports against nf-core/tools (1,893 channel
elements audited, 513 recoverable), Galaxy training-material, and EDAM — each with a
patch and tests, not just a bug report.

### What I ship

**[inha-tb](/TilakSharma07/inha-tb)** —
QSAR and docking against *M. tuberculosis* InhA, built so the headline number is
the honest one. 2,107 curated ChEMBL records, 1,417 unique molecules. A random
train/test split overstates ROC-AUC by 0.069–0.119 because Bemis–Murcko
scaffolds sit on both sides of it, so every number outside the full table is the
scaffold-split one: 0.841, against 0.911 random. Docking is reported as the
weaker method it turned out to be, after redocking the co-crystallised ligand
into 4TZK reproduced its pose to 0.23 Å RMSD.

**[16s-amplicon-report](/TilakSharma07/16s-amplicon-report)** —
16S amplicon analysis that refuses to write a report when its own checks fail.
81 validation checks run before any output is produced: read counts must
reconcile, relative abundances must sum to one, corrected p-values must not fall
below their raw values. At three samples per group it computes that no result can
reach padj < 0.05 for any arrangement of the data, warns, and marks the detection
check skipped rather than reporting a false null. 142 tests, CI on Python
3.9/3.11/3.12.

**[scRNAseq-PBMC-Analysis](/TilakSharma07/scRNAseq-PBMC-Analysis)** —
single-cell atlas of COVID-19, influenza and healthy PBMCs (GSE149689, 20
donors). QC thresholds derived from the data by median + 3 MAD rather than the
customary fixed 5%; composition tested per donor, not per cell, because a
cell-level test on 11,000 cells returns implausible p-values for any difference.
Borderline cluster labels are reported with their margin over the runner-up.

**[RNA-Seq-Differential-Expression](/TilakSharma07/RNA-Seq-Differential-Expression)** —
bulk DE on COVID-19 PBMCs (GSE152418) with DESeq2 and Reactome
over-representation. 1,141 DE genes, 203 enriched pathways. IFI27 acts as a
positive control: the run halts if it is not significantly up, so a contrast
specified backwards cannot silently reach the README.

**[plant-gene-family](/TilakSharma07/plant-gene-family)** —
gene family characterization from NCBI in one command. Membership verified from
domain annotation rather than BLAST hits; every dropped sequence appears in an
exclusion table with its reason. Recovers 72 WRKY genes in *Arabidopsis*, matching
the accepted family size, and 101 in rice, inside the published 100–125 range.
71 tests, offline CI.

**[nf-fastq-qc](/TilakSharma07/nf-fastq-qc)** — Nextflow DSL2
FASTQ QC with a hard validation gate: a failing sample stops the run instead of
flowing downstream unnoticed. 42 tests, and CI verifies the gate actually fires
rather than just that the pipeline runs.

**[protein-domain-burden](/TilakSharma07/protein-domain-burden)** —
conserved-domain burden of ClinVar missense variants. 23,264 variants across 60
clinically interpreted genes mapped onto CDD domains; 62 of 174 domains come out
enriched for pathogenic missense. Reporting density is the obvious confound, so
the result is held against two controls: a 200-iteration within-gene label
permutation (null mean 0.005 significant domains, empirical p = 0.005) and a
symmetric benign counter-test returning 28 benign-enriched domains with zero
overlap against the pathogenic set. All 23,264 parsed reference residues were
matched to their fetched sequences before any analysis ran, the pipeline exiting
rather than continuing on a mismatch. 80 offline tests on Python 3.10 and 3.12.

**[rnaseq-de-GSE60450](/TilakSharma07/rnaseq-de-GSE60450)** —
bulk DE on mouse mammary gland (GSE60450): 7,453 DE genes of 16,037 tested. The
point of the repo is a risk most pipelines report without testing. The two
lactating libraries hold 54.0 and 53.0 percent of their reads in 17 milk-protein
and secretory genes, so an apparent enrichment of translation pathways could be a
normalisation artefact rather than biology. Refitting the whole model with those
genes excluded by gene family rather than by abundance — so the exclusion set does
not depend on the libraries under test — leaves 15 of 16 translation gene sets
significant, maximum NES shift 0.03 across 717 pathways, none dropped out.

### Upstream contributions

Three defects in production bioinformatics tooling, each one a check that reported
clean because it could never fire. Every claim measured over the project's own
corpus before a fix was proposed.

| Project | Finding | Measured impact |
|---|---|---|
| [nf-core/tools](https://github.com/nf-core/tools) | EDAM lookup built from a single property, holding 67 extension keys — writes an empty annotation where a term exists | Widening to labels and synonyms: **67 → 798 keys**, recovering **513 channel elements across 184 modules** |
| [galaxyproject/training-material](https://github.com/galaxyproject/training-material) | Citation linter `GTN:004` has a doubled slash in its regex and matches 0 links | Misses **47 legacy-host and 3 modern-host** PubMed links across **23 of 547 tutorials** |
| [EDAM Ontology](https://github.com/edamontology/edamontology) | File extension recorded for only **61 of 612** live format concepts — root cause of the nf-core defect | 6 proposed extension values sourced |

**Merged:** [galaxyproject/galaxy#23338](https://github.com/galaxyproject/galaxy/pull/23338) — *Remove the blinking ellipsis from LoadingSpan, keeping the spinner* · [galaxyproject/training-material#7093](https://github.com/galaxyproject/training-material/pull/7093) — *Fix the PMID regex in GTN:004*

**In review:** [nf-core/tools#4469](https://github.com/nf-core/tools/pull/4469) — *Signal EDAM load failure and widen the extension map* · [galaxyproject/training-material#7242](https://github.com/galaxyproject/training-material/pull/7242) — *Remove unused `Gtn::Linter.enumerate_all`*

### Working on

RNA-seq and scRNA-seq analysis · Nextflow pipelines · computational drug discovery (QSAR, docking) · member of the [nf-core](https://nf-co.re) community.

### Available for freelance and contract bioinformatics work

tilaksharma273@gmail.com

---

Full portfolio with methods and figures: https://tilaksharma07.github.io
