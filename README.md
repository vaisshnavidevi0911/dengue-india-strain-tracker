# Dengue strain tracker: India

A small bioinformatics project that uses public dengue virus genome sequences from India to look at which serotypes were sequenced over the years and how the sequences within each serotype are related to each other.

**Author:** Vaisshnavi devi S.P  
**Data downloaded:** December 2026 (NCBI Virus)

## Question

Which dengue serotypes appear in public complete-genome sequences from India, how does the mix change over time, and how are the genomes within each serotype related?

## Data

- Source: [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus)
- Filters: Dengue virus (taxid 12637), host *Homo sapiens*, geographic region India, nucleotide completeness *complete*
- 106 sequences downloaded. One was removed (QB138978, a lab reference reagent, not a patient sample), leaving **105**.
- Serotype was taken from the organism name, because the Genotype column in the downloaded table was inconsistent (for example "3", "I" and "Cosmopolitan" mixed together).
- Collection year was taken from the collection date. Some dates were full dates and some were year only. Full dates were first read wrongly as numbers by Excel, which was found and corrected.

| Serotype | Sequences |
|---|---|
| DENV-1 | 30 |
| DENV-2 | 34 |
| DENV-3 | 25 |
| DENV-4 | 16 |
| **Total** | **105** |

## Methods

1. Downloaded sequences (FASTA) and metadata (CSV) from NCBI Virus.
2. Cleaned the table in Excel and Google Sheets: removed the reference sample, added Year and Serotype columns, checked counts.
3. Made a pivot table of sequences by year and serotype and plotted it as a stacked column chart.
4. For each serotype separately: built a tree using the NGPhylogeny.fr *FastTree/OneClick* workflow (MAFFT, BMGE, FastTree). Separate MAFFT web server alignments of each serotype are also included for reference.
5. Drew and coloured each tree by collection year in iTOL.

The IQ-TREE web server was unavailable when this project was done, so FastTree was used instead.

## Results

### Sequences by year and serotype

![Serotype by year](figures/serotype_by_year.png)

Grouped by period:

| Period | DENV-1 | DENV-2 | DENV-3 | DENV-4 |
|---|---|---|---|---|
| Before 2000 | 5 | 4 | 2 | 3 |
| 2000-2009 | 6 | 7 | 5 | 2 |
| 2010-2015 | 7 | 15 | 5 | 1 |
| 2016-2021 | 12 | 8 | 13 | 10 |

In this dataset, DENV-2 is the most frequently sequenced serotype in 2010-2015 (15 of 28 sequences), while 2016-2021 is led by DENV-3 (13) and DENV-1 (12), with DENV-4 rising from 1 to 10 sequences compared with the earlier period.

### Trees by serotype

One tree was built per serotype and coloured by collection year (light = older, dark = newer). Tree scales differ between pictures, so branch lengths should not be compared across trees.

**DENV-1 (30 sequences)**

![DENV-1 tree coloured by collection year](figures/dengue1_tree_by_year.png)

- Most sequences from 2016-2021 group together in one block.
- Sequences from 2005-2009 form their own group.
- The oldest sequences (1956-1982) sit at the bottom of the tree. One 2013 sequence (KJ755855.1) lies on a long branch among them.

**DENV-2 (34 sequences)**

![DENV-2 tree coloured by collection year](figures/dengue2_tree_by_year.png)

- Most sequences from 2010 onwards fall in a few main clusters, with older and newer samples partly mixed.
- A group on long branches contains some of the oldest sequences in the set (1960, 1971 and 1980) along with one from 2007.
- One 2021 sequence (OM639982.1) sits on its own long branch.

**DENV-3 (25 sequences)**

![DENV-3 tree coloured by collection year](figures/dengue3_tree_by_year.png)

- Most sequences from 2016-2020 form a large block, while sequences from 2005-2016 sit in separate groups above it.
- Two 2019 sequences (MZ285732.1 and MZ284953.1) share one long branch, close to the two oldest sequences (1966 and 1984).

**DENV-4 (16 sequences)**

![DENV-4 tree coloured by collection year](figures/dengue4_tree_by_year.png)

- Eight sequences from 2016-2021 group together.
- The oldest sequences (1961, 1962 and 1979) sit at the bottom of the tree.
- One 2019 sequence (MZ285058.1) lies on a very long branch.

## Limitations

- Only 105 public sequences. Many years have zero or one sequence, so early years tell us very little.
- Public sequences show what laboratories chose to sequence and upload, not how many people were infected. These patterns do **not** show how dengue actually spread in India.
- FastTree gives an approximate tree. The tree is exploratory and branch support was not examined in detail.
- Several sequences sit on unusually long branches (OM639982.1, MZ285732.1, MZ284953.1, MZ285058.1, KJ755855.1). These could reflect real genetic differences or data or alignment problems, and their cause was not investigated further.
- Four of these long-branch sequences (OM639982.1, MZ285732.1, MZ284953.1 and MZ285058.1) have normal full-genome lengths (10,723 to 10,735 bp), so they are not truncated. The reason for their long branches was not determined.
- The chart's year axis only shows years that have data, so gaps between years are not to scale.

## Files

```
data/        FASTA and metadata (original and cleaned)
alignment/   MAFFT alignments (one per serotype)
trees/       trees (Newick) for all four serotypes and iTOL annotation files
figures/     tree pictures and serotype-by-year chart
```

## Tools

NCBI Virus, Excel, Google Sheets, MAFFT, NGPhylogeny.fr (BMGE, FastTree), iTOL.
