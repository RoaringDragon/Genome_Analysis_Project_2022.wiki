Welcome to the Genome Analysis Project 2022 wiki!
This is a genome analysis project for the course Genome Analysis 1MB462 67615 VT2022 (Uppsala University). The project investigates _Leptospirillum ferriphilum_, following the work of a study by Christel et al. (2018). The aim of the project is to make a annotated genome assembly, as well ass doing a transcript study comparing  bioleaching  culture, grown in presence of chalcopyrite (CuFeS<sub>2</sub>), to continuous culture, using ferrous iron as substrate. The data is taken from the study and consists of DNA long reads made by PacBio singlemolecule real-time (SMRT) long-read sequencing, as well as RNA transcript short reads made with Illumina TruSeq Stranded total RNA kit with Paired-end reads.

## Method
First the long DNA reads where assembled into a genome assembly using canu (Phillippy et al. 2020, Phillippy et al.) with genome size 2.4m, on the Uppmax computer complex snowy. The assembly is then evaluated using Quast (Gurevich et al. 2013, QUAST), with a reference supplied with the data. The assembly is then annotated by Prokka (Seemann 2022) with options --prefix annotation --addgenes --kingdom Bacteria --species Leptospirillum_ferriphilum and --strain DSM_14647T. Homology where studied using blastn (NCBI 2008) against the reference. Artemis Comparison Tool where then used to visualize the syntheses od the two sequences.

The short RNA reads where trimmed using trimmomatic (usadellab.org) with phred33 and TruSeq3-PE.fa (Flutre 2022) as adapter. The quality of the fastq files, both before and after trimming, where analysed using FastQC (Babraham Bioinformatics). Bwa-MEM (Li 2022, Burrows-Wheeler Aligner) where used to map the RNA reads to the genome assembly and the result was piped into samtools (Li et al. 2022) for sorting and compression to the BAM format to save space. Samtools are then used to index the BAM files by gene name. Then the mapped reads are then counted by HTseq (Zanini et al. 2022, Anders) using the a gff file, ordered by position and indexed by gene name and --stranded no. In an Rscript DESEQ2 (Love et al. 2014) where then used for differential expression study using the countfiles from HTseq. Both result and summary was stored in files. In addition MA plot where made of the differential expresion as well as of expression with LFC shrinkage (Norm and apeglm (Zhu et al. 2019)). Finaly plotPCA where use to do principal component analysis on the expression and plot the principal components.

## Results
### assembly
The genome as a 200.01 times coverage and the resulting assembly is 2588783 bp long. The assembly consists of 3 contigs, compaired to the 2 found by the article Christel et al. (2018). Quality assesment of the assembly reveals that one of these are considerably longer than the other two, being 2577322 bp long, being the NG75 (length of configs making up 75% of the assembly). The GC content is 53.92, close to the 54.14 of the reference. Only the large contig was align to the reference, with 1.14 mismatches and 14.57 indels per 100 bp.
### annotation
Prokka found:
<ul>
<li>CDS: 2638</li>
<li>CRISPR: 1</li>
<li>gene: 2693</li>
<li>rRNA: 6</li>
<li>tRNA: 48</li>
<li>tmRNA: 1</li>
</ul>

Anders S. Counting reads in features with htseq-count — HTSeq 0.9.1 documentation. WWW document: https://htseq.readthedocs.io/en/release_0.9.1/count.html#count. Accessed 21 April 2022.
Babraham Bioinformatics. Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data. WWW document: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/. Accessed 8 April 2022.
Burrows-Wheeler Aligner. bwa.1. WWW document: http://bio-bwa.sourceforge.net/bwa.shtml. Accessed 19 April 2022.
Christel S, Herold M, Bellenberg S, El Hajjami M, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT. Applied and Environmental Microbiology 84: e02091-17.
Flutre T. 2022. timflutre/trimmomatic. 
Gurevich A, Saveliev V, Vyahhi N, Tesler G. 2013. QUAST: quality assessment tool for genome assemblies. Bioinformatics 29: 1072–1075.
Li H. 2022. lh3/bwa. 
Li H, Handsaker B, Danecek P, Marchall J, Ohan J, Davies R, Pollard M, Whitwham A, Ohan V. 2022. samtools(1) manual page. WWW document 21 February 2022: http://www.htslib.org/doc/samtools.html. Accessed 13 May 2022.
Love MI, Huber W, Anders S. 2014. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. doi 10.1101/002832.
NCBI. 2008. BLAST® Command Line Applications User Manual. National Center for Biotechnology Information (US)
Phillippy A, Koren S, Walenz B. canu Documentation. 55.
Phillippy A, Koren S, Walenz B. 2020. Canu Quick Start — canu 2.2 documentation. WWW document 2020: https://canu.readthedocs.io/en/latest/quick-start.html. Accessed 29 March 2022.
QUAST. QUAST 5.0.2 manual. WWW document: http://quast.sourceforge.net/docs/manual.html#sec2. Accessed 30 March 2022.
Seemann T. 2022. Prokka: rapid prokaryotic genome annotation. 
usadellab.org. TrimmomaticManual_V0.32.pdf. WWW document: http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf. Accessed 13 May 2022.
Zanini F, Simon A, Putri G. 2022. HTSeq: High-throughput sequence analysis in Python — HTSeq 2.0.1 documentation. WWW document 4 April 2022: https://htseq.readthedocs.io/en/master/. Accessed 21 April 2022.
Zhu A, Ibrahim JG, Love MI. 2019. Heavy-tailed prior distributions for sequence count data: removing the noise and preserving large differences. Bioinformatics 35: 2084–2092.
