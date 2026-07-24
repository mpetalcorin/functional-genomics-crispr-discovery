# Functional Genomics CRISPR Discovery

![Functional Genomics CRISPR Discovery workflow](functional_genomics_crispr_workflow_diagram.png)

A reproducible, literature-benchmarked demonstration of pooled CRISPR screening, synthetic-lethal target discovery, and translational validation in homologous-recombination-deficient cancer.

The project models an end-to-end functional-genomics programme in which genome-scale perturbation data are converted into mechanistically interpretable and experimentally prioritised oncology targets. The principal biological use case is BRCA1-deficient cancer, with emphasis on POLQ-mediated theta-mediated end joining, replication-stress dependencies, and PARP-inhibitor resistance.

> **Data statement:** All datasets are synthetic. Numerical assumptions reproduce plausible experimental scales, effect directions, and biological relationships reported in peer-reviewed, PubMed-indexed studies. The results are methodological demonstrations and should not be interpreted as new experimental or clinical findings.

## Scientific objectives

The workflow addresses five linked questions:

1. Can pooled CRISPR screening recover core-fitness genes and BRCA1-deficient selective dependencies?
2. Can a factorial design distinguish genotype-selective depletion from drug-specific resistance?
3. Do orthogonal pharmacology and complex biological models support the leading targets?
4. Can combinatorial CRISPR and Perturb-seq-style analyses explain underlying molecular mechanisms?
5. How should evidence from multiple assays be integrated into a translational target-prioritisation decision?

## Workflow

The project implements the following analytical sequence:

1. **Pooled CRISPR library simulation** with multiple sgRNAs per gene and non-targeting controls.
2. **Factorial screening** in wild-type and BRCA1-knockout cells treated with vehicle or olaparib.
3. **Screen quality control**, including guide representation, zero-count rate, Gini coefficient, replicate correlation, principal-component analysis, and control separation.
4. **Gene-level hit calling** for HRD-selective dependencies and drug-by-genotype interactions, with false-discovery-rate correction.
5. **Pathway enrichment** to identify convergence on DNA repair, replication stress, and theta-mediated end joining.
6. **Dose-response validation** using simulated POLQ-inhibitor and olaparib responses.
7. **Drug-combination analysis** using Bliss independence.
8. **3D organoid validation** across heterogeneous HR-deficient and HR-proficient models.
9. **Combinatorial CRISPR analysis** to resolve synthetic-lethal and genetic-rescue interactions.
10. **Perturb-seq-style single-cell profiling** of DNA-damage, repair, replication-stress, apoptotic, and cell-cycle programmes.
11. **Integrated target prioritisation** combining genetic selectivity, statistical confidence, guide consistency, mechanistic support, model generalisation, tractability, resistance relevance, and safety penalties.
12. **Design sensitivity analysis** evaluating the effects of guide multiplicity and biological replication on recall and precision.

## Molecular rationale

BRCA1 and BRCA2 support homologous recombination, replication-fork protection, and accurate repair of DNA double-strand breaks. Loss of this pathway creates compensatory dependence on alternative repair and replication-stress responses. POLQ is central to theta-mediated end joining and can maintain survival when homologous recombination is impaired. ATR, CHEK1, and WEE1 help stabilise stressed replication forks and coordinate cell-cycle progression.

The project also models PARP-inhibitor resistance through loss of TP53BP1, RIF1, MAD2L2, and Shieldin components. These perturbations can alter DNA-end protection and partially restore resection-dependent repair in BRCA1-deficient cells. At the systems level, the workflow therefore distinguishes three classes of signal:

- General cellular fitness.
- Genotype-selective vulnerability.
- Treatment-specific sensitisation or resistance.

## Repository contents

| File | Description |
|---|---|
| `functional_genomics_crispr_discovery.ipynb` | Executed Jupyter notebook containing data simulation, statistical analysis, visualisation, interpretation, and exported results. |
| `functional_genomics_crispr_workflow_diagram.png` | Graphical overview of the functional-genomics and translational-validation workflow. |
| `functional_genomics_crispr_discovery_manuscript.docx` | Two-column manuscript with expanded scientific background, methods, results, discussion, figures, references, and supplementary material. |
| `README.md` | Project documentation. |

Running the notebook creates a `functional_genomics_outputs/` directory containing publication-quality figures, CSV tables, and a machine-readable analysis summary.

## Main analyses

### Pooled CRISPR screen

The synthetic library contains 1,200 genes, four sgRNAs per gene, and 300 non-targeting controls. Endpoint measurements are generated for four biological states, each with three replicates:

- Wild type, vehicle.
- BRCA1 knockout, vehicle.
- Wild type, olaparib.
- BRCA1 knockout, olaparib.

Guide-level log2 fold changes are aggregated into gene-level contrasts. Statistical testing uses replicated guide observations and Benjamini-Hochberg correction.

### HRD-selective dependency contrast

The principal dependency contrast is:

```text
BRCA1-knockout vehicle − wild-type vehicle
```

Negative values indicate preferential depletion in BRCA1-deficient cells.

### Drug-by-genotype interaction

The interaction contrast is:

```text
(BRCA1-knockout olaparib − BRCA1-knockout vehicle)
− (wild-type olaparib − wild-type vehicle)
```

Positive values identify perturbations preferentially enriched under olaparib in the BRCA1-deficient background, consistent with resistance.

### Orthogonal validation

The notebook extends screening evidence through:

- Four-parameter logistic dose-response fitting.
- Bliss combination analysis.
- HRD-stratified organoid modelling.
- Pairwise CRISPR interaction residuals.
- Single-cell pathway-program scoring.
- Evidence-weighted target prioritisation.

## Key outputs

The demonstration is designed to recover:

- HRD-selective dependencies centred on POLQ and replication-stress pathways.
- PARP-inhibitor resistance mechanisms involving TP53BP1-RIF1-Shieldin biology.
- Genotype-selective pharmacological responses.
- Synthetic-lethal and genetic-rescue interactions.
- Perturbation-specific single-cell transcriptional states.
- A transparent, evidence-weighted target shortlist.

## Reproducing the analysis

Run all notebook cells:

1. Generate all synthetic datasets.
2. Perform quality control and statistical analyses.
3. Display interpretation directly below each analysis.
4. Save figures and tables to `functional_genomics_outputs/`.
5. Write a JSON summary of the principal numerical results.

No external dataset download is required.

## Software requirements

The notebook was designed for Python 3.10 or later and uses:

- NumPy.
- pandas.
- SciPy.
- Matplotlib.
- scikit-learn.
- statsmodels.
- Jupyter Notebook.
- nbformat and nbclient.

## Literature foundation

The simulation and analysis architecture is informed by peer-reviewed, PubMed-indexed studies of pooled CRISPR screening, MAGeCK analysis, sgRNA design, POLQ dependency, PARP-inhibitor resistance, 3D functional screening, and Perturb-seq. Complete references and DOI links are provided in the notebook and manuscript.

Representative studies include:

- Wang et al. Genetic screens in human cells using the CRISPR-Cas9 system. *Science* (2014).
- Li et al. MAGeCK enables robust identification of essential genes from genome-scale CRISPR-Cas9 knockout screens. *Genome Biology* (2014).
- Hart et al. High-resolution CRISPR screens reveal fitness genes and genotype-specific cancer liabilities. *Cell* (2015).
- Ceccaldi et al. Homologous-recombination-deficient tumours are dependent on POLQ-mediated repair. *Nature* (2015).
- Zatreanu et al. POLQ inhibitors elicit BRCA-gene synthetic lethality and target PARP-inhibitor resistance. *Nature Communications* (2021).
- Jaspers et al. Loss of 53BP1 causes PARP-inhibitor resistance in BRCA1-mutated mammary tumours. *Cancer Discovery* (2013).
- Adamson et al. and Dixit et al. Pooled CRISPR perturbation with single-cell transcriptomic readouts. *Cell* (2016).
- Replogle et al. Genome-scale Perturb-seq. *Cell* (2022).

## Interpretation boundaries

This repository demonstrates analytical reasoning and workflow integration. It does not replace:

- Experimental confirmation with independent sgRNAs.
- CRISPR-resistant complementation or rescue experiments.
- Orthogonal CRISPRi, CRISPRa, or base-editing validation.
- Direct measurement of editing efficiency at DNA, RNA, and protein levels.
- Normal-cell counter-screens and therapeutic-window assessment.
- Patient-derived model validation.
- In vivo efficacy, pharmacokinetic, pharmacodynamic, or toxicological studies.

## Potential extensions

The framework can be extended to:

- Base-editing or saturation-mutagenesis screens.
- CRISPR activation and interference screens.
- Multi-omic Perturb-seq with chromatin accessibility.
- In vivo pooled screening.
- Patient-derived organoid cohorts.
- Bayesian hit prioritisation and uncertainty propagation.
- Integration with DepMap, TCGA, CCLE, proteomic, or drug-sensitivity datasets.
- Prospective experimental design and power optimisation.

## Citation

When using or adapting this repository, cite the repository and associated manuscript:

```text
Petalcorin, M. I. R. Functional Genomics CRISPR Discovery: A literature-benchmarked
workflow for pooled CRISPR screening, synthetic-lethal target discovery, and
translational validation in homologous-recombination-deficient cancer. GitHub, 2026.
```

## Author

**Mark I. R. Petalcorin, PhD**  
Molecular biology, biochemistry, cancer research, functional genomics, and machine learning.

## Licence

MIT
copyright remains with the author and reuse requires permission.

