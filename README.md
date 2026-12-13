## Tilak Sharma

M.Sc. Botany (University of Kota) — plant biology background, applied to reproducible
sequence analysis. I build small tools that produce a defensible answer, not a notebook
that runs once. Upstream: measured defect reports against nf-core/tools (1,893 channel
elements audited, 513 recoverable), Galaxy training-material, and EDAM — each with a
patch and tests, not just a bug report.

### nf-core/modules — RTGTOOLS_VCFEVAL

A test that passed on 8 December failed on 9 December with no change to the code,
the container or the test data. `rtg vcfeval` stamps `##fileDate` into the VCF header
in combine and ga4gh modes, so the md5 of the file — and of its `.tbi` index — moves
at midnight UTC. Eight VCFs sat in the test work directories; exactly one carried a
date line. The fix hashes the variant records through nft-vcf instead of the file.
[#14432](https://github.com/nf-core/modules/pull/14432) and
[#14467](https://github.com/nf-core/modules/pull/14467), both merged.

https://raw.githubusercontent.com/TilakSharma07/TilakSharma07/main/assets/nfcore_vcfeval_story.mp4

### Publications and tools

**[The interpreter is part of the model](https://doi.org/10.20944/preprints202611.3128.v1)** —
*Preprints* 2026, 202611.3128. One QSAR pipeline re-run across three software environments with the
input data, feature matrix and train/test splits held bitwise identical. Random forest and logistic
regression reproduce every metric exactly; gradient-boosted trees move Matthews correlation by 0.047.
The drift is not monotonic in version distance, and perturbing 1,678 input cells by 4.6×10⁻¹³
reproduces every metric to six decimals — so an environment file that pins libraries but not the
interpreter does not pin the number.

**[leakaudit](https://github.com/TilakSharma07/leakaudit)** — `pip install leakaudit` ·
[doi:10.5281/zenodo.24609917](https://doi.org/10.5281/zenodo.24609917) —
dependency-free static analyser for data leakage in Python source and Jupyter notebooks: a scaler
fitted before the split, feature selection outside the fold, resampling over the whole table, a
random split across rows sharing a patient or scaffold, held-out data passed as `eval_set`, cells
executed out of order. Severity grades come from measurement rather than convention — fitting a
scaler before the split is graded *medium* (+0.004 AUC, p = 0.35) while selecting features on all
data is graded *high* (+0.093, p < 1e-6). Scans scikit-learn's 671 source files in 0.1 s with no
code-level findings. 20 tests, CI on Python 3.9–3.13.

Archived with citable DOIs on Zenodo: [inha-tb](https://doi.org/10.5281/zenodo.24561219) ·
[protein-domain-burden](https://doi.org/10.5281/zenodo.24561221) ·
[rnaseq-de-GSE60450](https://doi.org/10.5281/zenodo.24561223) ·
[nf-fastq-qc](https://doi.org/10.5281/zenodo.24561225) ·
[scRNAseq-PBMC-Analysis](https://doi.org/10.5281/zenodo.24561227) ·
ORCID [0009-0002-8764-904X](https://orcid.org/0009-0002-8764-904X)

**Available for freelance and contract bioinformatics work** — tilaksharma273@gmail.com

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

**Merged:** [galaxyproject/galaxy#23338](https://github.com/galaxyproject/galaxy/pull/23338) — *Remove the blinking ellipsis from LoadingSpan, keeping the spinner* · [galaxyproject/training-material#7093](https://github.com/galaxyproject/training-material/pull/7093) — *Fix the PMID regex in GTN:004* · [galaxyproject/training-material#7242](https://github.com/galaxyproject/training-material/pull/7242) — *Remove unused `Gtn::Linter.enumerate_all`* · [nf-core/modules#14432](https://github.com/nf-core/modules/pull/14432) — *Make the mode-dependent RTGTOOLS_VCFEVAL outputs optional so all five `--output-mode` values work* — bug found by measurement; 11 tests, one real and one stub run per mode

**In review:** [nf-core/tools#4469](https://github.com/nf-core/tools/pull/4469) — *Signal EDAM load failure and widen the extension map* (127/127 CI checks passing)

### Working on

RNA-seq and scRNA-seq analysis · Nextflow pipelines · computational drug discovery (QSAR, docking) · member of the [nf-core](https://nf-co.re) community.

### Available for freelance and contract bioinformatics work

tilaksharma273@gmail.com

---

[ORCID 0009-0002-8764-904X](https://orcid.org/0009-0002-8764-904X) · [Google Scholar](https://scholar.google.com/citations?user=ilEFEoAAAAAJ)

Full portfolio with methods and figures: https://tilaksharma07.github.io
