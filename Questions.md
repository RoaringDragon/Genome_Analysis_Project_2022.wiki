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

**- How different do different assemblers perform for the same data?**
-

**- Can you see any other letter apart from AGTC in your assembly? If so, what are those?** 
No other characters have been found.

** What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**
N50 and N90 gives the length of shortest contig that is needed to make up 50% and 90% of the genome respectivly with as few contigs as posible. It is like a measurment of a median length of the contig lenghts.

Longest contig can be a measurment on how well the assembly have been able to align sequences.
Number of ORFs and total size could posibly be compaired to refference if available,  but neither is directly a quality measurment.
Completeness gives an idea how much of the genome is still gaps. 


