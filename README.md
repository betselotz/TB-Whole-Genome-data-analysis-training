# Day 1 – Basic Linux Syntax

## Learning Objectives

By the end of this day you will be able to:

- Navigate the Linux file system confidently
- Create, copy, move, rename and delete files/directories
- Inspect real FASTQ files
- Use pipes (`|`) and redirection (`>`, `>>`)
- Write simple `for` loops and bash scripts
- Install Miniforge/conda and create course environments
- Install the SRA Toolkit

---

## Current Data

You already have the following paired-end FASTQ files:

```text
~/TB_Genomics_training/raw_reads/
├── SRR001_1.fastq.gz
├── SRR001_2.fastq.gz
├── SRR002_1.fastq.gz
├── SRR002_2.fastq.gz
├── SRR003_1.fastq.gz
├── SRR003_2.fastq.gz
├── SRR004_1.fastq.gz
├── SRR004_2.fastq.gz
├── SRR005_1.fastq.gz
├── SRR005_2.fastq.gz
├── SRR006_1.fastq.gz
├── SRR006_2.fastq.gz
├── SRR007_1.fastq.gz
├── SRR007_2.fastq.gz
├── SRR008_1.fastq.gz
└── SRR008_2.fastq.gz
