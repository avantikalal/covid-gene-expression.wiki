# Shared data

## FastQC/MultiQC files for NHBE infected cells:
https://github.com/avantikalal/covid-gene-expression/blob/master/MultiQC-FastQC.zip

## Differential Analysis EdgeR and DESeq2
Mari: I performed DE analyis pairwise for gene counts between the samples (described below); all files along with reports can be downloaded [here](https://fex.insa-lyon.fr/get?k=g8NlLddBY4eJD3Sxr9n).
Some minor comments: reports are either infected vs control (of each virus) or take into account multiple samples together. Multiple-sample files are mainly there for visualization, but no differential expression analysis was made taking into account all of them together for normalization. As we have too much library size variation (check for instance Inf-H1N1-2), I used the direct infected versus mock conditions of each viral condition for normalization and subsequent DE.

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