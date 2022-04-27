Welcome to the Genome Analysis Project 2022 wiki!
This is a genome analysis project for the course Genome Analysis 1MB462 67615 VT2022 (Uppsala University). The project investigates _Leptospirillum ferriphilum_, following the work of a study by Christel et al. (2018). The data is taken from the study and consists of long reads made by PacBio singlemolecule real-time (SMRT) long-read sequencing, as well as transcript short reads made with Illumina TruSeq Stranded total RNA kit with Paired-end reads.

First the long DNA reads where assembled into a genome assembly using canu ran on the Uppmax computer complex snowy. The assembly was evaluated using Quast with the articles reference genome as reference. Then the genome where annotated using Prokka. Homology where studied using blastn against reference. 

The short RNA reads where trimmed using trimmomatic and the quality of the fastq files where analysed using FastQC. Bwa where used to map the RNA reads to the genome assembly and the result was piped into samtools for sorting and compression to the BAM format to save space. Samtools are then used to index the BAM files. Then the mapped reads are then counted by HTseq using the a gff file.

Reference: 
Christel S, Herold M, Bellenberg S, El Hajjami M, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT. Applied and Environmental Microbiology 84: e02091-17.