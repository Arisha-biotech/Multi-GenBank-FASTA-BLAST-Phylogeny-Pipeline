 Multi-GenBank, FASTA, BLAST & Phylogeny Pipeline

This repository contains my end-to-end bioinformatics pipeline built in Python and Biopython. In this project, I wanted to cover the complete sequence analysis workflow—starting from fetching raw multi-protein and multi-DNA GenBank records directly from NCBI, calculating biochemical and nucleotide properties, converting and reading FASTA files, running BLASTp and BLASTn homology searches, and building a phylogenetic tree to see how bacterial plasmids are related.

Why I Built This Project

Raw GenBank files hold a lot of biological annotations, but downstream tools like BLAST and sequence aligners need clean FASTA sequences to work properly. I built this two-part notebook to practice moving smoothly between GenBank, FASTA, and XML formats while automating real sequence characterization tasks in Google Colab.

What Happens in Each Part of the Notebook


Part 1: Multi-Protein GenBank Characterization & BLASTp Analysis

1. Fetching Protein Records from NCBI: Using Bio.Entrez (esearch and efetch), I searched the NCBI Protein database for 15 bacterial hypothetical proteins and saved all of them together into a single multi-GenBank file (mtb_hypothetical.gp).
2. Parsing & Counting Features: I parsed each record with SeqIO.parse to inspect its organism details, sequence length, and GenBank features (Protein and source) using Python's Counter.
3. Biochemical Profiling: Using Bio.SeqUtils.ProtParam (ProteinAnalysis), I calculated the molecular weight (kDa), isoelectric point (pI), instability index, stability status, and GRAVY hydrophobicity score for every protein and exported the table to protein_biochemical_profile.csv.
4. Functional Identification via BLASTp: Because these sequences were listed as hypothetical proteins, I ran NCBIWWW.qblast (blastp against refseq_protein) and parsed the XML output using NCBIXML.read to identify their conserved protein family, alignment score, and E-value. I also added a local XML cache check so the cell loads saved results instantly without hanging if NCBI's public server is busy.
5. Protein Visualizations: Using Matplotlib and Seaborn, I plotted Molecular Weight vs. Isoelectric Point across the neutral pH 7.0 line to separate stable and unstable proteins, along with a bar chart showing overall amino acid percentages.

Part 2: Multi-DNA GenBank Feature Extraction, FASTA Conversion & Phylogenetics

1. Fetching Bacterial Plasmid DNA Records: Switching to the NCBI Nucleotide database (db="nuccore"), I downloaded 5 complete Escherichia coli plasmid DNA sequences (5,000 bp to 25,000 bp) into multi_plasmids.gb.
2. Converting GenBank to FASTA & Harvesting CDS Genes: Using SeqIO.write, I exported the full plasmid sequences into full_plasmids.fasta. Then, I looped through every CDS (coding sequence) feature in the plasmids, extracted the exact gene sequences with feat.extract() (which automatically handles reverse-complement strands), calculated each gene's GC content (gc_fraction), and saved all 39 harvested genes into harvested_cds.fasta and harvested_cds_profile.csv.
3. Reading & Inspecting the Multi-FASTA File: To verify the exported sequences and demonstrate direct FASTA parsing, I read harvested_cds.fasta back into Python using SeqIO.parse(..., "fasta") to inspect header IDs, gene descriptions, lengths, and GC percentages.
4. Nucleotide BLAST (blastn) on a Harvested Gene: I selected a harvested plasmid coding gene from the FASTA file and ran blastn against NCBI's nucleotide (nt) database, parsing the alignment score and E-value with NCBIXML.read.
5. Pairwise Alignment & UPGMA Phylogenetic Tree: Finally, I aligned the 5 plasmid sequences using Biopython's PairwiseAligner, converted similarity scores into a pairwise genetic distance matrix (DistanceMatrix), constructed a UPGMA evolutionary tree (DistanceTreeConstructor), saved it in standard Newick format (plasmid_phylogeny.nwk), and plotted the tree with Bio.Phylo.

Files in This Repository

•Multi_GenBank_FASTA_BLAST_Phylogeny_Pipeline.ipynb — Complete Jupyter/Colab notebook with step-by-step explanations, code, and outputs.

• mtb_hypothetical.gp — Multi-protein GenBank file containing 15 bacterial protein records.

• multi_plasmids.gb — Multi-DNA GenBank file containing 5 complete E. coli plasmid genomes.

• full_plasmids.fasta & harvested_cds.fasta — Converted Multi-FASTA files of full plasmids and 39 extracted coding sequences.

• protein_biochemical_profile.csv & harvested_cds_profile.csv — Summary tables of protein properties and gene GC percentages.

• blast_result.xml & dna_blast_result.xml — Saved NCBI BLASTp and BLASTn XML alignment outputs.

• plasmid_phylogeny.nwk — Newick format file of the UPGMA plasmid phylogenetic tree.

• protein_biochemical_plot.png, amino_acid_composition.png, & plasmid_phylogenetic_tree.png — High-resolution figures generated during the analysis.

Tools & Libraries Used

• Python 3 (executed in Google Colab)
• Biopython (Entrez, SeqIO, SeqRecord, ProtParam, SeqUtils, NCBIWWW, NCBIXML, PairwiseAligner, Phylo)
• Pandas (for organizing sequence tables and exporting CSV files)
• Matplotlib & Seaborn (for biochemical scatterplots, amino acid bar charts, and tree visualization)

How to Run This Project

1. Open Multi_GenBank_FASTA_BLAST_Phylogeny_Pipeline.ipynb directly in Google Colab using the Open in Colab badge at the top of the notebook.
2. Run the cells sequentially from top to bottom. Biopython installs automatically in the first cell, and saved XML files in results/ ensure the BLAST steps execute smoothly without server timeouts.
