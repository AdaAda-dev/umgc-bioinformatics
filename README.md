# UMGC Bioinformatics Computing — BIFS 614

Notebooks from **BIFS 614**, a graduate course in my M.S. Biotechnology (Bioinformatics) at the **University of Maryland Global Campus (UMGC)**, completed May–June 2025, plus a data structures and algorithms notebook from the same programme.

These are coursework notebooks, shared as project work: small, focused pieces of bioinformatics computing in Python — reading sequence files, scoring base quality, counting k-mers, and working with variant data.

## Notebooks

| File | What it does |
|---|---|
| `bifs614-homework-1-q4-5.ipynb` | Parses FASTQ records and computes **Phred quality scores**: converts quality characters to scores and totals them per read — the basics of sequencing-data quality |
| `bifs614-assignment-2-q4.ipynb` | **K-mer analysis**: finds all k-mers of length *k* (over a range of *k*) in a DNA sequence, counts them and records their positions, ranks the most frequent k-mers, and plots the k = 5 frequency distribution with pandas/matplotlib |
| `bifs614-midterm-q10.ipynb` | Works with **VCF-style variant data**: loads a small mitochondrial variant table (CHROM, POS, REF, ALT, genotype fields for two patients) into pandas for inspection and analysis |
| `data-structures-and-algorithms-q6.ipynb` | A **FASTQ → FASTA converter** built as a data-structures exercise: reads a FASTQ file record by record, stores converted records in a list, and writes FASTA output |

## Tools

Python (graduate-training level), Jupyter, pandas, matplotlib.

## Context and honesty notes

- **Programme:** M.S. Biotechnology (Bioinformatics), University of Maryland Global Campus, Jan 2025 – Dec 2026. BIFS 614 notebooks date from May–June 2025.
- These notebooks are individual coursework exercises. They show how I work with sequence and variant data in Python; my professional analysis work (R and SQL, on public-health surveillance data) was done on employer systems and is not reproduced here.
- My capstone project — *How Air Quality Affects the Nose's Microbial Community* (BIOT 670I) — is in the companion repository, `air-quality-nasal-microbiome-capstone`.

## About me

Adanna Chiori — bioinformatics and health data professional, PMP®-certified, based in London, Ontario, Canada. Scientific Officer II at the Nigeria Centre for Disease Control and Prevention, Oct 2024 – Sep 2026.

- Portfolio: https://adanna-chiori.intentcycle1.chatgpt.site/
- LinkedIn: https://www.linkedin.com/in/adannachiori
