Welcome to MetaComp, the pipeline for comparative metagenomics!

# 1. MetaComp framework
- Creates KO groups fasta files based on GFF annotation and contig fasta files: MCparse.py
- Aligns the sequences to the KEGG GENE database and filter the alignment based on sequence length and identity: MCalign.py
- Builds a phylogenetic tree for the alignments: MCtree.py

# 2. Parsing


# 3. Alignment
### 3.1 Querying KEGG API
### 3.2 Align sequences to KEGG db (using macse)
### 3.3 Alignment filtering
Filters sequences based on identity with the KEGG db and length.

# 4. Tree building

# 5. Other features