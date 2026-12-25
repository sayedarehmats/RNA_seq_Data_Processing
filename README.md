# IL-6 RNA-seq: raw reads to gene counts

Processing one public RNA-seq sample from FASTQ files to a gene count table.

**Sample:** SRR19034602 (GEO GSE202045), human primary hepatocytes, IL-6, 6 h,
replicate 3, paired-end.

## Workflow
FastQC → fastp → FastQC → HISAT2 (hg19) → SAMtools → strand test →
featureCounts (GENCODE v12)

## Results
| Item | Value |
|---|---|
| Raw read pairs | 12,745,997 |
| After trimming | 12,458,667 (97.7%) |
| Overall alignment rate | 97.14% |
| Pairs counted to genes | 9,943,034 |
| Genes with reads | 20,203 of 53,934 |

![15 genes with the most reads](results/top_genes.png)

## Quality notes
Base quality and adapter checks passed. FastQC flagged base content and
duplication, which are common in RNA-seq.

## Strand setting
`-s 1` (5,242,560) and `-s 2` (5,235,883) gave almost equal counts, so the
library is unstranded and `-s 0` was used.

## Files
| File | Content |
|---|---|
| `IL6_FASTQ.ipynb` | full code with outputs |
| `results/summary.csv` | main numbers |
| `results/gene_counts.csv` | read pairs per gene |
| `results/strand_test.csv` | strand test |
| `results/flagstat.txt`, `hisat2_log.txt` | alignment reports |

## How to run
Put these in Google Drive, then run the notebook in Google Colab from top to
bottom:
- FASTQ files of SRR19034602 (from ENA)
- HISAT2 hg19 genome index
- GENCODE release 12 annotation (GTF)

Tool versions are printed in the last cell.

## Limits
One sample only, so no conclusion about IL-6 effects. The original study used
TopHat2 and HTSeq, so their counts will differ.
