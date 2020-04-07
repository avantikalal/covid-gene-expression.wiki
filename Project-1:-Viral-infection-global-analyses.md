## Introduction

This wiki repository collects contributions related to the "Gene Expression" group in the COVID-19 Biohackathon April 5-11 2020. This page refers to one of the 5 projects from the Gene Expression group from the virtual BioHackathon of Covid-19 and aims at analysing RNAseq data from virus infected cells in order to detect key players in the dialogue of human and SARS-CoV-2.

A general page where you may find how the projects are related may be found [here](). The links to the other projects are given below:
2. [Human-viral infection analyses]()
3. [Risk Factors analyses]()
4. [Subtyping of expression response to drugs after COVID-19 infection]()
5. [Reporting findings to electronical medical records]()

## Methods
This project will follow a complete nextflow pipeline available [here]().

## Datasets
We have currently chosen three studies that compare the transcriptional response of several cell types to different viruses (with different time points and concentrations as stated below): 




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