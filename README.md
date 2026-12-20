# RNA-seq Data_Processing_Analysis: From Raw FASTQ Reads to Gene Counts

## Project Overview

This project demonstrates a practical single-sample RNA-seq data-processing workflow, starting with paired-end raw sequencing reads and ending with a gene-level count table.

The workflow includes sequencing quality assessment, adapter trimming, genome alignment, BAM processing, and gene-level quantification.

## Dataset

- **GEO accession:** [GSE202045](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE202045)
- **Sample accession:** SRR19034602
- **Sample description:** Human primary hepatocytes, IL-6 positive, 6 hours, replicate 3
- **Sequencing type:** Paired-end RNA-seq
- **Reference genome:** GRCh37 / hg19
- **Gene annotation:** GENCODE v12

The paired-end FASTQ files were previously downloaded and copied from an existing local project into this project's data directory.

## Workflow

1. **Quality control:** FastQC was used to assess the quality of raw sequencing reads.
2. **Read trimming:** fastp was used for adapter detection, trimming, and read filtering.
3. **Post-trimming quality control:** FastQC was run again to assess the processed reads.
4. **Genome alignment:** HISAT2 was used to align trimmed reads against the hg19 reference genome.
5. **BAM processing:** SAMtools was used for sorting, indexing, and alignment statistics.
6. **Gene quantification:** featureCounts was used to assign paired-end sequencing fragments to annotated genes.

## Key Results

- Approximately 97.75% of read pairs were retained after trimming.
- The overall HISAT2 alignment rate was 97.14%.
- featureCounts successfully assigned 9,943,034 alignments (68.3%).
- The resulting count table contained 53,934 annotated genes.
- 20,203 genes had nonzero assigned counts.

## Tools Used

- FastQC
- fastp
- HISAT2
- SAMtools
- featureCounts
- Python

## Repository Contents

- `RNA_seq_Data_Processing.ipynb` — workflow and analysis notebook.
- `results/` — gene counts, QC reports, and processing results.

## Important Limitation

This project processes one biological sample to demonstrate the complete workflow from raw sequencing reads to gene-level counts.

It does not perform differential gene expression analysis. A single sample cannot establish differences between IL-6-positive and IL-6-negative groups.

## Project Outcome

The project demonstrates practical experience with RNA-seq data processing, quality assessment, genome alignment, BAM file handling, and gene-level quantification.
