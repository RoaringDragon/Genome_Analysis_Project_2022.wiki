Welcome to the Genome Analysis Project 2022 wiki!
This is a genome analysis project for the course Genome Analysis 1MB462 67615 VT2022 (Uppsala University). The project investigates _Leptospirillum ferriphilum_, following the work of a study by Christel et al. (2018). The aim of the project is to make a annotated genome assembly, as well ass doing a transcript study comparing  bioleaching  culture, grown in presence of chalcopyrite (CuFeS<sub>2</sub>), to continuous culture, using ferrous iron as substrate. The data is taken from the study and consists of DNA long reads made by PacBio singlemolecule real-time (SMRT) long-read sequencing, as well as RNA transcript short reads made with Illumina TruSeq Stranded total RNA kit with Paired-end reads.

## Method
First the long DNA reads where assembled into a genome assembly using canu ran on the Uppmax computer complex snowy. The assembly was evaluated using Quast with the articles reference genome as reference. Then the genome where annotated using Prokka. Homology where studied using blastn against reference. 

The short RNA reads where trimmed using trimmomatic and the quality of the fastq files where analysed using FastQC. Bwa where used to map the RNA reads to the genome assembly and the result was piped into samtools for sorting and compression to the BAM format to save space. Samtools are then used to index the BAM files. Then the mapped reads are then counted by HTseq using the a gff file.

## Results