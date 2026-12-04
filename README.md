<div align="center">

# 🧬 MAD1L1 syndrome & aneuploidy

### Biallelic germline mutations in *MAD1L1* induce a syndrome of aneuploidy with high tumor susceptibility

[![Journal](https://img.shields.io/badge/Science-Advances-C8102E?style=for-the-badge)](https://www.science.org/doi/10.1126/sciadv.abq5914)
[![DOI](https://img.shields.io/badge/DOI-10.1126%2Fsciadv.abq5914-1F6FEB?style=for-the-badge)](https://doi.org/10.1126/sciadv.abq5914)
[![GEO](https://img.shields.io/badge/GEO-GSE197267-2E8B57?style=for-the-badge)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE197267)
[![ProteomeXchange](https://img.shields.io/badge/ProteomeXchange-PXD035765-8A2BE2?style=for-the-badge)](http://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD035765)
[![Zenodo](https://img.shields.io/badge/Zenodo-6960105-024DA1?style=for-the-badge&logo=zenodo&logoColor=white)](https://zenodo.org/record/6960105)

</div>

---

## 📖 Overview

This repository contains the analysis code for the study **"Biallelic germline mutations in *MAD1L1* induce a syndrome of aneuploidy with high tumor susceptibility"**, published in *Science Advances*.

> 📄 **Paper:** [science.org/doi/10.1126/sciadv.abq5914](https://www.science.org/doi/10.1126/sciadv.abq5914)

The analyses use single-cell RNA-seq data from a patient carrying biallelic germline *MAD1L1* mutations, both parents and two healthy controls. They cover single-cell transcriptomics, copy number inference to detect aneuploidy, and cell–cell interaction analysis.

---

## 📑 Table of contents

- [📊 Data](#-data)
- [🔬 Analysis workflow](#-analysis-workflow)
- [📂 Notebooks](#-notebooks)
- [🗂️ Repository structure](#️-repository-structure)
- [📝 Citation](#-citation)
- [👥 Authors](#-authors)

---

## 📊 Data

| Resource | Content | Accession |
|:--|:--|:--|
| 🧪 **GEO** | Single-cell RNA-seq | [**GSE197267**](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE197267) |
| 🧫 **ProteomeXchange** | Proteomics | [**PXD035765**](http://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD035765) |
| 💾 **Zenodo** | R and Python notebooks | [**6960105**](https://zenodo.org/record/6960105) |
| 🐙 **GitHub** | R and Python notebooks | [malumbreslab/MAD1L1_syndrome_aneuploidy](https://github.com/malumbreslab/MAD1L1_syndrome_aneuploidy) |

All data needed to evaluate the conclusions of the paper are available in the article and/or its Supplementary Materials.

### 👨‍👩‍👦 Samples

| Sample | Group |
|:--|:--|
| Patient | Biallelic *MAD1L1* mutations |
| Father | Heterozygous carrier |
| Mother | Heterozygous carrier |
| Control 1 | Healthy control |
| Control 2 | Healthy control |

---

## 🔬 Analysis workflow

```mermaid
flowchart LR
    A[CellRanger<br/>outputs] --> B[Preprocessing]
    B --> C[scRNA-seq analysis<br/>stats · DE · functional]
    B --> D[inferCNV<br/>aneuploidy]
    B --> E[CellPhoneDB]
    E --> F[Interaction<br/>analysis]
```

---

## 📂 Notebooks

| Notebook | Description |
|:--|:--|
| [`Preprocessing.ipynb`](scripts/Preprocessing.ipynb) | Preprocessing of single-cell data from the patient, father, mother and two controls, starting from CellRanger outputs |
| [`scRNAseq.ipynb`](scripts/scRNAseq.ipynb) | Full single-cell analysis: statistics, visualization, differential expression, functional analysis and aneuploidy |
| [`inferCNV.ipynb`](scripts/inferCNV.ipynb) | Inference of copy number variations from single-cell data |
| [`Interaction.ipynb`](scripts/Interaction.ipynb) | Processing of cell–cell interaction results from [CellPhoneDB](https://github.com/Teichlab/cellphonedb) |

> 💡 Run `Preprocessing.ipynb` first; the other notebooks start from its output.

---

## 🗂️ Repository structure

```
MAD1L1_syndrome_aneuploidy/
├── scripts/
│   ├── Preprocessing.ipynb
│   ├── scRNAseq.ipynb
│   ├── inferCNV.ipynb
│   └── Interaction.ipynb
└── README.md
```

---

## 📝 Citation

If you use this code or data, please cite:

```bibtex
@article{MAD1L1_aneuploidy,
  title   = {Biallelic germline mutations in MAD1L1 induce a syndrome of aneuploidy with high tumor susceptibility},
  journal = {Science Advances},
  year    = {2022},
  doi     = {10.1126/sciadv.abq5914}
}
```

---

## 👥 Authors

All scripts in this repository were developed by:

- **Agustín Sánchez-Belmonte**
- **Marcos Malumbres**

<div align="center">

---

</div>
