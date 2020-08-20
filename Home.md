Welcome to MetaComp, the pipeline for comparative metagenomics!

## 1. MetaComp framework
- Creates KO groups fasta files based on GFF annotation and contig fasta files: MCparse.py
- Aligns the sequences to the KEGG GENE database and filter the alignment based on sequence length and identity: MCalign.py
- Builds a phylogenetic tree for the alignments: MCtree.py

***
## 2. Parsing: MCparse.py
### 2.1 Input file
The input file is a comma-separated file with the sample ids in the first column, gff files in the second and the fasta files in the third.
Example:
- sample1,sample1_annotation.gff,sample1_contigs.fna
- sample2,sample2_annotation.gff,sample2_contigs.fna

### 2.2 Get KEGG ortholog groups fasta files
Creates fasta files of the KEGG ortholog groups based on .gff annotation and contig fasta file.

### 2.3 KEGG counts file
This script creates a count file of the KEGG ortholog groups with samples as columns and KEGG ids as rows (formatted to be used directly in deseq2 after reading the table).

***
## 3. Alignment: MCalign.py
### 3.1 KEGG API database
Queries the KEGG API using the KO number to retrieve all the sequences of the KO in the GENES db (hereafter will be referred to as KEGG db).

### 3.2 Alignment filtering
Filters the query sequences:
- Keeps only sequences starting with start codon (ATG)
- Trims the sequences at the first instance of a stop codon

### 3.3 Align sequences to KEGG db (using macse)
Aligns the KEGG db to the metagenomic gene sequences using macse (https://bioweb.supagro.inra.fr/macse/), as it allows to find frameshifts. The -seq_lr argument is used to allow lower penalties on the metagenomics sequences compared to the KEGG db sequences.
- Outputs a filtered fasta file 'K*****_clean.fasta'

***
## 4. Tree building: MCphylotree.py

***
## 5. Alignment statistics: MCalnstats.py

***
## 6. HyPhy ready file: MChyphy.py