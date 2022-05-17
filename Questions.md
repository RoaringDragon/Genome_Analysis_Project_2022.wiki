(I have attempted to answer the most of the questions for my own sake. But I have not answered all of them and have not done any extra analysis, so there is no need to look through this for grading.)

### Assembly
**- What information can you get from the plots and reports given by the assembler (if you get any)?**
L.Ferriphilum.report:
- [CORRECTION/READS] reads and bases, coverage, number of sequences of length ranges
- [CORRECTION/MERS] 16-mers occurances, max occurrences, total meres, distinct meres
- [CORRECTION/LAYOUT] statistics: origininal raw data, evidence, corrected, rescued, uncorrected
- [TRIMMING/READS] reads and bases, coverage, number of sequences of length ranges
- [TRIMMING/MERS] 22-mers occurances, max occurrences, total meres, distinct meres
- [TRIMMING/TRIMMING] parrameters, input and output, details
- [TRIMMING/SPLITTING] parrameters, input, processed, READS WITH SIGNALS, SIGNALS, TRIMMING
- [UNITIGGING/READS] reads and bases, coverage, number of sequences of length ranges
- [UNITIGGING/MERS] 22-mers occurances, max occurrences, total meres, distinct meres
- [UNITIGGING/OVERLAPS] statistics
- [UNITIGGING/CONTIGS] contigs, bubbles, unassembled, contig sizes 
- [UNITIGGING/CONSENSUS] contigs, bubbles, unassembled, contig sizes

Most of the report is statistics from intermediate steps.

**- What intermediate steps generate informative output about the assembly?**
Correction -> Trimming -> Unitigging

**- How many contigs do you expect? How many do you obtain?**
Expected 2 (the numbe of contigs they got in the paper), but got 3.

**- What is the difference between a ‘contig’ and a ‘unitig’?**
Unitig is higher confidence contig

**- What is the difference between a ‘contig’ and a ‘scaffold’?**
Scaffold is a set of contigs, but alowwing for gaps between the contigs.

**- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**
A k-mer is a subsequence of k bases. The benefit of large k-mers is that it's easier to make an assembly, as well as the ability of sufficiently large kmers of catching repeated sequences, often at the cost of containing more errors.

**- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**
Canu corrects long reads in high error regions (Phillippy et al.)

~~**- How different do different assemblers perform for the same data?**~~


**- Can you see any other letter apart from AGTC in your assembly? If so, what are those?** 
No other characters have been found.

### Quality
** What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**
N50 and N90 gives the length of shortest contig that is needed to make up 50% and 90% of the genome respectivly with as few contigs as posible. It is like a measurment of a median length of the contig lenghts.

Longest contig can be a measurment on how well the assembly have been able to align sequences.
Number of ORFs and total size could posibly be compaired to refference if available,  but neither is directly a quality measurment.
Completeness gives an idea how much of the genome is still gaps. 

**- How does your assembly compare with the reference assembly? What can have caused the differences?**
The assembly is slightly smaller than the refrence. It consists of 3 contigs, compaired to the 2 of the reffrence. The longest contig is very similar and the GC content is very close. However there are 1.14 % missmatches and 14.57% indels in the assembly compaired to the reference.

**- Why do you think your assembly is better/worse than the public one?**
The article authors most likely have more experience than me with the programs and may know of options I was unaware of when doing my assembly. The programs may however updated since thay did their study making this projects assembly slightly better. However in the end I whould trust the professionals published data over mine unless I had other sources backing my result up than just one reassembly. In addition the article got a much higher coverage over their contigs, most defensively making their assembly much more trustworthy. 

**- Is this expected? - Does that mean your assembly is bad? Why?**
If this project had used the same variables and the same versions of the same programs the result should be the same. However since there might have been updates to the programs and some differences in options may have occured. It doesnt necceraly mean this assembly is bad, but it may be worse (or better) than the papers.

### Annotation
**- What types of features are detected by the software? Which ones are more reliable a priori? - How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**
CDS: 2638
CRISPR: 1
gene: 2693
rRNA: 6
tRNA: 48
tmRNA: 1
tRNA might be most reliable, since it is very conserved.

**- Why is it more difficult to do the functional annotation in eukaryotic genomes?**
Eukaryotes are more difficult to annotate since they contain a lot more non coding sequences. Genes contain introns that are not translated with the exons. Many genes have alternate splicing. The regulatory sequences are more spread out than in prokaryotes.

**- How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**
1367
They may be proteins that have yet to be identified. These may be found in a proteomics study.

**- How can you evaluate the quality of the obtained functional annotation?**
The annotation can be compared to other sources, sucha as the article. One could also for each gene investigate if it exists and if it could be pressent in the genome. If the gene has a transcript this may be evidence of the genes existance. 

~~**- How comparable are the results obtained from two different structural annotation softwares?**~~

### Synteny
**- How relevant is the output format that you choose?**
The output format 6 of Blastn is used by ACT to generate a synteny. It reveals regions that are the same in the assembly compared to the reference. It is beneficial to know that the reference is of the same species (or at least closely related), and in turn that it is a relevant reference. This synteny study could also be used on a different database to find more references to compare the result to.

~~**- How do the resulting hits vary when you change the minimum e-value?**~~

**- How is the alignment score calculated?**
Score each aligned character pair and sum.

**- How important is the number of threads when you blast against a database, or
against a particular sequence?**
It depends on how big the reference database is. With a small database less threads may be necessary.

### Mapping
**- What percentage of your reads map back to your contigs? Why do you think that
is?**
| sample | % |
| -- | ----|
| 29 | 99.20 |
| 30 | 99.12 |
| 31 | 68.89 |
| 32 | 71.65 |
| 33 | 99.18 |

**- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?**
They may have been missed in the annotation. They me post transcriptional changed.
Expect much harder in eukaryotes as they have a lot more of post transcriptional changes and alternate splicing.

**- What percentage of reads map to genes?**

**- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?**

**- What do you interpret from your read coverage differences across the genome?**

**- Do you see big differences between replicates?**
No

### Read count
**- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?**
Most of the genes seems to be expressed.

~~**- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?**~~

### DESEQ2
**- If your expression results differ from those in the published article, why could it be?**
From the MA plots it is clear that there are both up and down regulated genes.

**- How do the different samples and replicates cluster together?**
In the PCA plot the PC1 component seem to be the most important, making up most of the variance. In that axis the continuous culture have low value. In PC2 the mineral culter cluster toward 0 whereas the continuous culture cluster to the extremes.

**- What effect and implications has the p-value selection in the expression results?**
The p value gives a value of significance for the expression differnce.

**- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?**
Q value is measurment of false positives.

~~**- Do you need a normalization step? What would you normalize against? Does
DESeq do it?**~~

**- What would you do to increase the statistical power of your expression analysis?**
More samples (biological replicates) could increase the available information, giving better results (especially for the PCA). Maby the annotation could also be improved by better and more references.

~~**- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data?**~~