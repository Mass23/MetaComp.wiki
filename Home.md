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

### 3.2 Align sequences to KEGG db (using macse)
Aligns the KEGG db to the metagenomic gene sequences using macse (https://bioweb.supagro.inra.fr/macse/), as it allows to find frameshifts. The -seq_lr argument is used for the metagenomic sequences to allow lower penalties compare to the KEGG db sequences.

### 3.3 Alignment filtering
Filters the alignment, for each sequence in the alignment:
- Trims the sequences so they start at the beginning of a codon and ends at the end of another.
- Trims the sequences when a stop codon or a frameshift is found.
- Calculate the identity with the KEGG db sequences and only keeps the sequence if the identity is higher than the defined threshold.
- Keeps the sequence if the trimmed length is higher than the length threshold.

### 3.4 Alignment statistics
Creates as file that contains GC, length, identity with the closest KEGG db sequence for all the sequences that passed filtering.

***
## 4. Tree building: MCphylotree.py

***
## 5. CodeML dn/ds analysis: MCselection.py