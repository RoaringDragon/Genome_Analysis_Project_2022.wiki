2022-03-29 
 Made project plan.
 Started working on script for running canu on snowy (2 cores). Sets "useGrid=False" Gets error related to number of cores and "maxThreads=2"

2022-03-30
 Made a version of the canu script with maxThreads=4 and it seems to work (still running on 2 cores). 
 The result generated where then evaluated using Quast.
 Made a script that uses Prokka to annotate the genome. 

2022-04-08
 Made a script for running trimmomatic. Started making script for running FastQC.

2022-04-19
 Finished script running FastQC. Made script for running blastn.
 Started working on a script for running bwa.

2022-04-21
 Redid the trimming, this time compressing the files
 Started working on running htseq

2022-04-27
 Made a gff file without the fasta seqion for use in htseq
 Finished the htseq code

2022-04-28
 Ran the htseq script.
 Started working on the deseq script

2022-05-02
 The output for htseq script is wrong so changed the code and reran this step.
 Worked on the code for deseq, but didn't finish it was hard testing before htseq finished.