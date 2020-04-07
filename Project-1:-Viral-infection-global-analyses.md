## Introduction

This wiki repository collects contributions related to the "Gene Expression" group in the COVID-19 Biohackathon April 5-11 2020. This page refers to one of the 5 projects from the Gene Expression group from the virtual BioHackathon of Covid-19 and aims at analysing RNAseq data from virus infected cells in order to detect key players in the dialogue of human and SARS-CoV-2.

A general page where you may find how the projects are related may be found [here](https://github.com/avantikalal/covid-gene-expression). The links to the other projects are given below:
2. [Human-viral infection analyses](https://github.com/avantikalal/covid-gene-expression/tree/master/project/human-RBP-analysis)
3. [Risk Factors analyses]()
4. [Subtyping of expression response to drugs after COVID-19 infection]()
5. [Reporting findings to electronical medical records]()

## Methods
This project will follow a complete nextflow pipeline available [here](https://github.com/avantikalal/covid-gene-expression/tree/master/project/SARS-CoV-2-infection/scripts).

## Datasets
We have currently chosen three studies that compare the transcriptional response of several cell types to different viruses (with different time points and concentrations as stated below): 
|  Study  |  Virus  |  Strain  |  Cell line  |  MOI  |  Time (hpi)  |
|  -----  |  -------  |  -----  |  -----  |  -----  |  -----    |
|  [GSE147507](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE147507)  |  SARS-CoV-2  |  USA-WA1/2020  |  NHBE  |  2  |  24 h  |
|  [GSE147507](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE147507)  |  SARS-CoV-2  |  USA-WA1/2020  |  A549  |  0.02  |  24 h  |
|  [GSE147507](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE147507)  |  RSV  |  A2  |  A549  |  15  |  24 h  |
|  [GSE147507](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE147507)  |  IAV  |  Puerto Rico/8/1934 (H1N1)  |  A549  |  5  |  9 h  |
|  [GSE122876](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE122876)  |  MERS-CoV  |  HCoV-EMC/2012  |  Callu-3  |  2  |  24 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  MERS-CoV  |  HCoV-EMC/2012  |  MRC5  |  0.1  |  24 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  MERS-CoV  |  HCoV-EMC/2012  |  MRC5  |  3  |  24 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  MERS-CoV  |  HCoV-EMC/2012  |  MRC5  |  0.1  |  48 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  MERS-CoV  |  HCoV-EMC/2012  |  MRC5  |  3  |  48 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  SARS  |  Urbani strain  |  MRC5  |  0.1  |  24 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  SARS  |  Urbani strain  |  MRC5  |  3  |  24 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  SARS  |  Urbani strain  |  MRC5  |  0.1  |  48 h  |
|  [GSE56192](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE56192)  |  SARS  |  Urbani strain  |  MRC5  |  3  |  48 h |


# Shared data

## Differential Analysis EdgeR and DESeq2
Mari: I performed DE analyis pairwise for gene counts between the samples (described below); all files along with reports can be downloaded [here](https://fex.insa-lyon.fr/get?k=g8NlLddBY4eJD3Sxr9n).
Some minor comments: reports are either infected vs control (of each virus) or take into account multiple samples together. Multiple-sample files are mainly there for visualization, but no differential expression analysis was made taking into account all of them together for normalization. As we have too much library size variation (check for instance Inf-H1N1-2), I used the direct infected versus mock conditions of each viral condition for normalization and subsequent DE.

Datasets used:
|  Fastq  |  Sample  |
| ------  | ------ |
|  3-9-mock1-13_S20  |  Mock-H1N1-1  |
|  3-9-mock2-14_S1  |  Mock-H1N1-2  |
|  3-9-wt1-15_S2  |  Inf-H1N1-1  |
|  3-9-wt2-16_S16  |  Inf-H1N1-2  |
|  CoV002-CoV2-1-indexG4_S4  |  Inf-CoV-1  |
|  CoV002-CoV2-2-indexG5_S5  |  Inf-CoV-2  |
|  CoV002-CoV2-3-indexG6_S6  |  Inf-CoV-3  |
|  CoV002-mock1-indexG1_S1  |  Mock-CoV-1  |
|  CoV002-mock2-indexG2_S2  |  Mock-CoV-2  |
|  CoV002-mock3-indexG3_S3  |  Mock-CoV-3  |
|  SARS004-CoV2-1_S4  |  Inf-CoV-NHBE-1  |
|  SARS004-CoV2-2_S5  |  Inf-CoV-NHBE-2  |
|  SARS004-CoV2-3_S6  |  Inf-CoV-NHBE-3  |
|  SARS004-mock-1_S1  |  Mock-CoV-NHBE-1  |
|  SARS004-mock-2_S2  |  Mock-CoV-NHBE-2  |
|  SARS004-mock-3_S3  |  Mock-CoV-NHBE-3  |
|  svRNA184-RSV-1-indexF4_S16  |  Inf-RSV-1  |
|  svRNA184-RSV-3-indexH9_S18  |  Inf-RSV-2  |
|  svRNA184-mock-1-indexF1_S13  |  Mock-RSV-1  |
|  svRNA184-mock-3-indexF3_S15  |  Mock-RSV-2  |

## RNA-binding proteins and PWMs
Contains data on RNA-binding proteins and PWMs from ATtRACT, as well as the SARS-CoV-2 reference genome.
https://drive.google.com/drive/folders/1m6E85wyqLoIZpTuhYM9lq0NWtKy7-0e7?usp=sharing