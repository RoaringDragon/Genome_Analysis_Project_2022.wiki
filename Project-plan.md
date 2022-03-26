The project aim is to make and annotate a genome assembly for the _Leptospirillum ferriphilum_ bacteria, as well as investigating transcript data of the genes. The bacteria is a gram negative acidophile that can derive energy from oxidizing iron (Fe<sup>+2</sup>). The bacteria is used in biomining for extracting copper from calcopyrite (CuFeS<sub>2</sub>). Data is taken from a study by Christel et al. (2018) that generated also a genome assembly, as well as compared transcript from a culture grown in a medium to one grown under bioleaching conditions, simulating biomining. By investigating the genome genes responsible for important functions in the bacteria. The transcript may also reveal what specific genes are important for the processes utilized in biomining as well as how the bacteria is affected by stress factors during the bioleaching. 

The DNA was generated using PacBio singlemolecule real-time (SMRT) long-read sequencing. The FastQC format will be used since it holds information of the quality of the reads. The reads will be trimmed using Trimmomatic, removing the low quality reads. The Canu will be used to make the genome assembly, this is likely the main bottleneck of the project, and likely will have to run overnight.
The quality of the alignment will be assessed using Quast and MUMmerplot. Prokka will then be used to functionally annotate the genome. The genome and its synteny will then be compared with Blastn. The RNA-seq reads will then be mapped using BWA and finaly the diferential expressoin will be analysed using Htseq. The two latter steps may also be bottleneck of the project, both most likely taking several hours.

The first step is to do the trimming, however this is not expected to be to much of a bottleneck. The genome assembly obviously will have to be done before the quality assessment and the transcript is mapped. Therefore this step will have to be done before 19/4. By the end of week 17 the synteny study needs to be finished. Finally the aim is for the RNA transcript mapping, as well as the transcript study, done by 11/5


What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)

How will you organize your data? (see “Project Organization”)

Reference:
Christel S, Herold M, Bellenberg S, El Hajjami M, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT. Applied and Environmental Microbiology 84: e02091-17.
