Welcome to the Genome Analysis Project 2022 wiki!
This is a genome analysis project for the course Genome Analysis 1MB462 67615 VT2022 (Uppsala University). The project investigates _Leptospirillum ferriphilum_, following the work of a study by Christel et al. (2018). The aim of the project is to make a annotated genome assembly, as well ass doing a transcript study comparing  bioleaching  culture, grown in presence of chalcopyrite (CuFeS<sub>2</sub>), to continuous culture, using ferrous iron as substrate. The data is taken from the study and consists of DNA long reads made by PacBio singlemolecule real-time (SMRT) long-read sequencing, as well as RNA transcript short reads made with Illumina TruSeq Stranded total RNA kit with Paired-end reads.

## Method
First the long DNA reads where assembled into a genome assembly using canu (Phillippy et al. 2020, Phillippy et al.) with genome size 2.4m, on the Uppmax computer complex snowy. The assembly is then evaluated using Quast (Gurevich et al. 2013, QUAST), with a reference supplied with the data. The assembly is then annotated by Prokka (Seemann 2022) with options --prefix annotation --addgenes --kingdom Bacteria --species Leptospirillum_ferriphilum and --strain DSM_14647T. Homology where studied using blastn (NCBI 2008) alignment against the reference (out format 6). Artemis Comparison Tool (Abbott et al. 2007) where then used to visualize the syntheses of the two sequences.

The short paired end RNA reads where trimmed using trimmomatic (usadellab.org) with phred33 and TruSeq3-PE.fa (Flutre 2022) as adapter. First using ILLUMINACLIP, cutting adapters, and then SLIDINGWINDOW, reading from 5´ cutting when detecting low quality. The quality of the fastq files, both before and after trimming, where analysed using FastQC (Babraham Bioinformatics). Bwa-MEM (Li 2022, Burrows-Wheeler Aligner) where used to map the RNA reads to the genome assembly and the result was piped into samtools (Li et al. 2022) for sorting and compression to the BAM format to save space. Samtools are then used to index the BAM files by gene name. Then the mapped reads are then counted by HTseq (Zanini et al. 2022, Anders) using the a gff file (with the end FASTA sequence removed), ordered by position and indexed by gene name and --stranded no. In an Rscript DESEQ2 (Love et al. 2014) where then used for differential expression study using the countfiles from HTseq. Both result and summary was stored in files. In addition MA plot where made of the differential expresion as well as of expression with LFC shrinkage (Norm and apeglm (Zhu et al. 2019)). The shrinkage reduces how many differential expressions is considered significant to reduce false positives. Finaly plotPCA where use to do principal component analysis on the expression and plot the principal components.

## Results and Discussion

### Assembly
The resulting assembly is 2588783 bp long, shorter than the 2610531 bp assembly of the reference. The assembly consists of 3 contigs, compared to the 2 found by the article Christel et al. (2018). Quality assessment of the assembly reveals that one of these are considerably longer than the other two, being 2577322 bp long, being the NG75 (length of configs making up 75% of the assembly). This contig has 22.21 times coverage, much lower than the 574 coverage of the article. The GC content is 53.92, close to the 54.14 of the reference. Only the large contig was align to the reference, with 1.14 mismatches and 14.57 indels per 100 bp. In other words the long contig is the most significant, bu tit may contain some missassemblies.

### Annotation
| Type | found | article |
| --- | ---- | ---- |
| CDS | 2638 | 1846 + 1969 |
| gene | 2693 | 2541 |
| rRNA | 6 | 6 |
| tRNA | 48 | 48 |
| tmRNA | 1 | 1 |
| CRISPR | 1 | 1 |
> **Table 1** Annotated elements by Prokka compaired to the once found by the article 

The article found fewer genes , finding 2541, compaired to the 2693 in **Table 1**. This may mean that some found by prokka are false positives. However some may be real genes not found by the article authors. The number of CRISPR repeats and RNA genes are exactly the same as the article. The no protein coding RNA genes are very conserved and may therefore be easier to find by the annotation algorithm. The CRISPR repeat is specifically mentioned by the article as being hard to find using short reads, but is detectable with long reads. Many of the CDSs (1367) found are hypothetical proteins.

### Synteny
![image](https://user-images.githubusercontent.com/98014574/168803162-7751f138-86a3-4f81-aa61-be979bf6e285.png)
> **Figure 1** Synteny comparison assembly (above) to reference (belove), generated using Artemis Comparison Tool. Inversions in blue and colinearity in red.

The big blue hourglass shape, in **Figure 1**, represents the majority of the main contig of the assembly. It is aligned inverted to the refrence. The red lines point betwean sequences that are the same (in the same direction). The syntheses between the assembly and the reference reveals that they are mostly the same (only inverted compaired to each other).

### RNA preprocessing
![download](https://user-images.githubusercontent.com/98014574/168309778-2285def2-2bc0-465b-9536-317adff52aaf.png)
> **Figure 2** Per base sequence quality unprocesed forward reads sample 29 (continous culture)

![download](https://user-images.githubusercontent.com/98014574/168309907-f8f98979-c9c5-48de-bc08-49d45b0bac9c.png)
> **Figure 3** Per base sequence quality (paired) trimmed forward reads 29 (continous culture)

![download](https://user-images.githubusercontent.com/98014574/168309951-30b8ecd2-f11b-4988-8d66-2e979227e7e0.png)
> **Figure 4** Per base sequence quality unprocessed reverse reads 29 (continous culture)

![download](https://user-images.githubusercontent.com/98014574/168309979-8df4fb9e-6173-4da2-8081-c38800ce0ece.png)
> **Figure 5** Per base sequence quality (paired) trimmed reverse reads 29 (continous culture)

![image](https://user-images.githubusercontent.com/98014574/168581804-11712493-e38b-44c5-bbd2-f260447b1aa2.png)
> **Figure 6** Summary quality unprocesed reads sample 29 (continous culture)

![image](https://user-images.githubusercontent.com/98014574/168581559-d5b99b79-8f83-4a4f-b90b-9e46f40fa4d8.png)
> **Figure 7** Summary quality (paired) trimmed forward reads sample 29 (continous culture)

![image](https://user-images.githubusercontent.com/98014574/168581900-4fc5fb83-ca17-4f28-b6cd-3559b543e7d0.png)
> **Figure 8** Per base sequence quality (paired) trimmed reverse reads sample 29 (continous culture)

![image](https://user-images.githubusercontent.com/98014574/168587494-1fc40f33-647a-4cae-b6f0-d232bfdba01b.png)
> **Figure 9**

![image](https://user-images.githubusercontent.com/98014574/168587521-d14b0eb0-64b3-4e68-b36b-2f1435fa330b.png)
> **Figure 10**

In **Figure 2** and **Figure 4** it is clear that the per base sequence quality was much lower in the forward reads as well as at the end of the reads. This pattern was observed in all of the cultures (although here only showing one). The trimmed reads, seen in **Figure 3** and  **Figure 4**, have a clear quality increase, especially at the end of the reads. There is also an improvement in Per tile sequence quality, see **Figure 6** and **Figure 7**. The trimming doe not alter the Per sequence GC content or the per base sequence content. The adapter content is reduced to zero after trimming. However the trimmed sequences also preform worse in in length distribution, see **Figure 9** and **Figure 10**. The trimming of the sequences have made all sequences shorter, but all sequences have been trimmed differently meaning they now all have different lengths. In addition the trimmed reverse stands (**Figure 8**) also show overrepresented sequences. However since these measurements only preform bad enough to give warnings and over all the quality seem to have improved the trimmed reads where chosen to be sufficiently good to be used.

### Transcript differential analysis
![MAplot](https://user-images.githubusercontent.com/98014574/168585304-5947b3a3-5f91-4ab2-bf10-6e3c2ba3ed87.png)
> **Figure 11** Ma plot of differential expression. Blue is differential expressed. Gray is unsignificantly differentially expressed.

![lfcMAplot_apeglm](https://user-images.githubusercontent.com/98014574/168584007-174b1c6f-9516-4f70-89c5-d9c779386de0.png)
> **Figure 12** Ma plot of differential expression with LFC shrinkage using Norm algorithm. Blue is differential expressed. Gray is unsignificantly differentially expressed.

![lfcMAplot_apeglm](https://user-images.githubusercontent.com/98014574/168584119-3e81c108-d500-4330-9d5a-077e0321c657.png)
> **Figure 13** Ma plot of differential expression with LFC shrinkage using apeglm algorithm (Zhu et al. 2019). Blue is differential expressed. Gray is unsignificantly differentially expressed.

There are several transcripts found that have been found to have a differential expression, in the MA plot in **Figure 11**. LFC shrinkage is aplied, both using the Norm algorithm (from the DESEQ2 pakage) and the apeglm algorithm (Zhu et al. 2019), seen in **Figure 12** and **Figure 13** respectively. The shrinkage results in mostly the same genes being considered significant, with some exceptions right on the border where the gray meat the blue.

![image](https://user-images.githubusercontent.com/98014574/168589701-5a2e34ed-40a1-4a12-9c2a-7e4db24ff230.png)
> **Figure 14** PCA plot differential expression

The PCA plot shows the result of a principal component analysis. The values in continuous culture samples seem to cluster to the low PC1, whereas the mineral culture cluster to higher values. In the PC2 axis the continuous culture tend to be either higher or lower than the mineral culture, whereas the mineral culture tend to cluster around 0. There is clearly higher variation in the PC1 axis.

## Conclution
The genome assembly is seemingly decent. Although the coverage is relatively low compared to the reference it does not deviate drastically. The result of the annotation found more genes than the article, but whether or not these are false positives or real genes not found by the article needs further investigation. Fever CDSs where found. This may possibly mean that some of the earlier hypothetical proteins (that is part of this category) could have been proven and therefore no longer being hypothetical. But this can also be because of errors in the assembly or the annotation leading to the CDSs not being found.

It is clear that several of the transcripts are differently expressed in mineral culture compared to the continuous. There are several transcripts that are either higher expression or lower expression. The article makes it clear that the bioleaching environment causes stress on the acidophile. This may explain the lower expressions of some transcripts. It is likely that the transcripts with higher expression are related to the stress response, but also maybe to the oxidation process. Some of the lowered transcripts may also relate to processes that the acidophile do not need in the bioleaching environment, such as the carbon fixation also mentioned by the article. In the PCA the CP1 component seems to be the most important component. The mineral culture seem to have a much higher value, possibly meaning that this component carries information about the transcripts that have higher expression in mineral culture. Specific studies of individual transcripts could be a way of getting more definitive results on what functions the different proteins have in the organism.