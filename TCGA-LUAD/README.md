# TCGA-LUAD: Target Discovery Using Integrated Bioinformatics Analysis

## Project Overview

This project focuses on identifying and prioritizing potential biomarker and therapeutic target candidates in Lung Adenocarcinoma (LUAD) using integrated bioinformatics analysis.

The study combines transcriptomic data, differential gene expression, functional enrichment, pathway analysis and independent dataset validation.

## Research Objectives

- Analyze gene expression data from TCGA-LUAD.
- Identify and prioritize candidate genes.
- Perform Gene Ontology (GO) enrichment analysis.
- Conduct KEGG Gene Set Enrichment Analysis (GSEA).
- Evaluate candidate gene expression across clinical stages using an independent dataset.
- Explore biological interactions and potential research targets.

## Datasets

| Dataset | Purpose |
|---|---|
| TCGA-LUAD | Primary transcriptomic analysis |
| GSE50081 | Independent stage-association analysis |

## Tools and Technologies

- R programming
- TCGAbiolinks
- DESeq2
- STRINGdb
- Gene Ontology
- KEGG
- GSEA
- RStudio

## Analysis Workflow

1. TCGA-LUAD data acquisition
2. Data preprocessing and quality assessment
3. Differential gene expression analysis
4. Candidate gene ranking and prioritization
5. GO functional enrichment
6. KEGG preranked GSEA
7. Independent validation using GSE50081
8. Protein-protein interaction analysis
9. Integrated biological interpretation

## Key Findings

- A 15-gene Tier 1 candidate set was identified.
- AGER showed significant stage-associated expression in GSE50081.
- AGER stage association: p = 9.741 × 10⁻⁵.
- KEGG cell-cycle pathway showed strong enrichment (NES = 2.545660).
- Integrated analysis provided biological evidence for candidate prioritization.

### Tier 1 Candidate Genes

AGER, CAV1, TEK, IL6, S1PR1, RGCC, FCN3, EMP2, EDNRB, CDH5, ACVRL1, ANGPT4, CD36, PECAM1 and ADRB2.

## Research Significance

This project demonstrates how multiple bioinformatics approaches can be integrated to investigate cancer-related molecular patterns and prioritize potential research candidates.

## Limitations

This is an in-silico computational study. Experimental validation is required before establishing therapeutic relevance or clinical applications.

## Researcher

**Sejal Sharma**

M.Sc. Bioinformatics  
Dr. D. Y. Patil ACS College, Pune

Research Interests: Cancer Bioinformatics, Computational Biology, Genomics and AI/ML.
