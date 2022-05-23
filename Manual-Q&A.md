# 1. Reads quality control 
## Tools: FastQC
### * What is the structure of a FASTQ file?
For example, here are a paried reads of 2 fq files in this project <br>
`RNA_short_trimmed_1P.fq.gz`
```
@SRR6040095.1.1 HWI-ST840:508:HYLVFADXX:1:1101:1217:1966 length=101
CCAGCTTGTAACCCGGGTGGGGGCAATAAGATCATGGAACATTGGTTCGATTCACCGAGTCGGG
+
BCCDFFFFHHHHHJJIJCFGIJIIIJJJCHIGHIIJIIIIJIHGE;AEEFDEEDEEC@B=?BDD
```
`RNA_short_trimmed_2P.fq.gz`
```
@SRR6040095.1.2 HWI-ST840:508:HYLVFADXX:1:1101:1217:1966 length=101
CATGGTTCAATTAGAATCAACCTACAGAGCCAATGTTGGATCTAAGTGACATCAGCCTGTTATCCTTCCACTGCCAAGAGCGGGAGGTTTTCGCTGCTCTG
+
BCCFFBDEHHHHFHHIJJIJJJJJJIFHGGIIJIJIJIIJJIJIJJEGHIIHHIHIIHHHIJJIJGIHJGHIIIJIJHHHHFFD>BDBBDDDDDBDBDCDD

```
Fastq files are text files that store sequencing data, which contain the sequence information of the sequencing sequence (reads) and the corresponding sequencing quality information.<br>
A FASTQ file normally uses four lines per sequence.
The first line starts with "@", followed by Illumina sequencing identifiers (Sequence Identifiers) and description text (optional); the second line is the base sequence; the third line starts with "+", followed by Illumina sequencing Identifier and description (optional); the fourth line is the sequencing quality(ASCII format) of the corresponding sequence.  

### * How is the quality of the data stored in the FASTQ files? How are paired reads identified?
* the quality of sequence (4th line) is stored as ASCII characters that represent the Phred score.
Phred quality score is used to indicate the measure of base quality in DNA sequencing. A Phred Score of 20 indicates the likelihood of finding 1 incorrect base call among 100 bases(In other words, the precision of the base call is 99% with a 1% chance of error).A Phred Score of 20 or above is acceptable usually.<br>
To see the [Quality Score Encoding](https://support.illumina.com/help/BaseSpace_OLH_009008/Content/Source/Informatics/BS/QualityScoreEncoding_swBS.htm)
* for the paired reads, the forward strand has header follows by `.1` and the reverse strand has **same** header follows by `.2`, The reverse reads are stored in another file and have the same order as the first file (forward strand). The examples has been given above`SRR6040095.1.1` `SRR6040095.1.2`.


### * How is the quality of your data?
we use FastQC tool to check quality of trimmed DNA Illumina short reads 
>SRR6058604_scaffold_11.1P.fastq.gz<br>
>SRR6058604_scaffold_11.2P.fastq.gz<br>

and only 2 files of untrimmed RNA Illumina short reads(since rest of RNA reads have been trimmed by teacher).

>SRR6040095_scaffold_11.1.fastq.gz<br>
>SRR6040095_scaffold_11.2.fastq.gz<br>

The DNA Illumina short reads are already trimmed, so the quality is good.<br>
These raw RNA Illumina short reads's quality is not good, since they haven't been trimmed before; and after trimming, the quality becomes much better.

### * What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
As for the low quality of raw RNA sequence, the un-cutted adapters could be the reason, and if we use them directly, maybe get failure in RNA mapping.
we can use trimming to trim low quality sequences and adapters.
***

# 2. Reads preprocessing
## Trimmomatic
### How many reads have been discarded after trimming?<br>
Read pairs:<br>
before:<br>
`SRR6040095_scaffold_11.1.fastq.gz` Total sequences:1494547
`SRR6040095_scaffold_11.2.fastq.gz` Total sequences:1494547
after<br>
`RNA_short_trimmed_1P.fq.gz` Totalsequences: 1430486
`RNA_short_trimmed_2P.fq.gz` Total sequences: 1430486
so 1494547-1430486

### How can this affect your future analyses and results?<br>
Trimmomatic removes the adapter and low-quality reads and raises the sequence quality, thus will be beneficial to RNA mapping in future analysis. But there might be a potentially negative effect if the deletion causes some missing of expression data.

### How is the quality of your data after trimming?<br>
most of the adapter has been removed from the reads and all bases are in the green area.
### What do the LEADING, TRAILING and SLIDINGWINDOW options do?
LEADING:3 remove low quality bases (bases with a quality of less than 3) from the beginning of read(5’ end)
TRAILING:3 remove low quality bases (bases with a quality of less than 3) from the end of read(3’ end)
SLIDINGWINDOW:4:20 scan the read with a 4 base window and cut when the average quality per base falls below 20
***
----------------------------------------------
# 3.Genome Assembly
## DNA assembly(Canu. Pilon. RepeatMasker)
## RNA assembly(Trinity)
### What information can you get from the plots and reports given by the assembler (if you get any)?<br>
check the Canu `DNA_pacbio_assembly_11.report` [here](https://github.com/dreamy326/Genome_Analysis_course/blob/main/Result/01_DNA_long_assembly_canu/DNA_pacbio_assembly_11.report), we can get summary of info, like contig number and length, k-mer, corrected data sth like this.

#### What intermediate steps generate informative output about the assembly?<br>
Canu operates in three phases: correction, trimming and assembly. The correction phase will improve the accuracy of bases in reads. The trimming phase will trim reads to the portion that appears to be high-quality sequence, removing suspicious regions such as remaining SMRTbell adapter. The assembly phase will order the reads into contigs, generate consensus sequences and create graphs of alternate paths.

### How many contigs do you expect? How many do you obtain?<br>
`DNA_pacbio_assembly_11.report`:
```
[UNITIGGING/CONSENSUS]
-- Found, in version 2, after consensus generation:
--   contigs:      678 sequences, total length 31187781 bp (including 35 repeats of total length 552289 bp).
--   bubbles:      81 sequences, total length 1577710 bp.
--   unassembled:  6930 sequences, total length 44594370 bp.
--
-- Contig sizes based on genome size 24mbp:
--
--            NG (bp)  LG (contigs)    sum (bp)
--         ----------  ------------  ----------
--     10     2001739             2     4145705
--     20     1436430             3     5582135
--     30      887720             5     7800239
--     40      660233             8     9835149
--     50      356180            13    12215309
--     60      266870            21    14665074
--     70      173064            32    16963795
--     80      111555            48    19221527
--     90       60068            77    21645265
--    100       27869           139    24016637
--    110       18549           247    26406041
--    120       12194           406    28811697

```

### What is the difference between a ‘contig’ and a ‘unitig’?<br>
A contig is a set of overlapping DNA segments that together represent a consensus region of DNA. When the assembler searches for groups of overlapping fragments that together make a standard sequence, and do not overlap fragments with conflicting sequences. Such nondisputed and assembled groups of fragments are called unitigs. A unitig is a special kind of contig.<br>
Contigs consist of one or more unitigs and a contiguous sequence of ordered unitigs is called contigs.<br>
contig: A maximal set of reads in a layout which in aggregate cover a contiguous interval.
unitig: A uniquely assembleable subset of overlapping fragments. A unitig is an assembly of fragments for which there are no competing choices in terms of internal overlaps. 


### What is the difference between a ‘contig’ and a ‘scaffold’?<br>
Contigs are contiguous sequences because they are reconstructed from overlapping reads thus have no gaps. <br>
A scaffold is a portion of the genome sequence reconstructed by chaining contigs together using additional information about the relative position and orientation of the contigs in the genome, thus includes contigs and gaps.<br>

### What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?<br>

k-mers are subsequences of length k contained within a biological sequence and could be used to construct de Bruijn graph. <br>
the paper chose K-mer size of 738Mb. <br>
Smaller k-mer length causes more overlap graphs and will be more complicated (the graph will have alternative paths if the k-mer is smaller than the repeated length of the sequence), but it could identify the reads with small overlaps.<br>
Bigger k-mer will create a less complexity de Bruijn graph and resolve repeat sequences easily but might miss the reads with small overlaps.

### Some assemblers can include a read-correction step before doing the assembly.
What is this step doing? <br>
Canu : The correction phase will improve the accuracy of bases in reads. The trimming phase will trim reads to the portion that appears to be high-quality sequence, removing suspicious regions such as remaining SMRTbell adapter.

### How different do different assemblers perform for the same data?<br>
use Canu for the long reads assambly, and we also use bwa to align the short reads to the assably genome of Canu, then use Plion to polish assembly genome . We can check the Quast show after bwa and Plion the genome's quality become better than Canu.that's a good method.
PacBio long reads have higher error rate, while Illumina short reads will cost much time to do assembly, so we use both of them and get better quality assembly genome.

### Can you see any other letter apart from AGTC in your assembly? If so, what are those?<br>
I can't find other thing. but someone said they have Ns in assembly which maybe means represents any nucleotide. <br>
This [page](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp) shows a list of letters and the meanings in fasta files.

***
---------------------------------------------------

# 4. Assembly evaluation
## QUAST
### What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)<br>
I already make some notes [here](https://github.com/dreamy326/Genome_Analysis_course/wiki/Supplement-Knowledge#concepts-n50-l50-ng50-lg50-na50-nga50-and-misassemblies.)
Adding the sequence length of the contigs from longest to shortest and stop when they are including 50% or larger present of the total length, N50 is the length of the shortest contig used. N90 is similar with N50 but the contigs should including 90% or larger present of the total length. Larger N50 and N90 values means longer contigs, which means the assembly quality is higher. All of the measures should be used to summarize the quality of the assembly because a good assembly depends on many different factors. We need to consider N50 and N90 to know the length of contigs and the largest contig size to check the coverage on the reference genome, also compare the size of the genome, total size and number of ORFs, and the completeness with the reference genome.<br>
the durian genome(highly heterozygous) is better to compare with the reference genome to check the quality.

### How does your assembly compare with the reference assembly? What can have
caused the differences?<br>
see the Quast result, our assembly genome has high genome fraction(%), but in the plot, assembly genome line higher than reference, means we have more contaminant or heterzygous gene problem.

### Why do you think your assembly is better/worse than the public one?<br>
mine is worse than that of paper.
Eukaryotic genomes are large and complex, thus not easy to assemble. In the paper, before using the longer K-mer for assembly, they performed complex preprocessing and parameter optimization on the genome, but I did not perform these steps.

###  When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
Is this expected?
Does that mean your assembly is bad? Why?<br>
I don't need to do the metagenome for this paper, so skip this question.
-------------------------------
***
# 5. Annotation
## BRAKER. EggNOGmapper
### What types of features are detected by the software? Which ones are more reliable a priori?<br>
BRAKER: Coding regions (CDS), RNAs (rRNA, tRNA, tmRNA), signal peptides and repeat regions. eggNOGmapper: precomputed eggNOG-based orthology entries.
using widely conserved regions will be more reliable. Since we are using eukaryotic genomes and there are introns in the coding regions, thus not very reliable.

### ***How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?<br>

### Why is it more difficult to do the functional annotation in eukaryotic genomes?<br>
The main reason is the presence of exons and introns, the introns should be correctly predicted. Multiple splicing of genes is also causing the function annotation in eukaryotic genomes more difficult because this will make one gene produce multiple proteins with different functions. It is necessary to provide transcriptome as evidence/hint in functional annotation of eukaryotic genomes in order to know the possibilities of multiple splicing of genes.

### How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?<br>
Hypothetical proteins (HPs) are the proteins predicted to be expressed from an open reading frame, making a substantial fraction of proteomes in both prokaryotes and eukaryotes. <br>
with these annotation tools, there maybe many gene with unknown function.then we can use blast to see the homology genes to check the functions.<br>


###  How can you evaluate the quality of the obtained functional annotation?<br>
IGV.
We could check the annotation from different tools and see if there is any consensus between them. We could also compare our result with known organisms or using BLAST to validate our annotation.

### * How comparable are the results obtained from two different structural annotation softwares?<br>
In this project, only BRAKER was used to do functional annotation so there is no different structural annotation software. Since we are using eukaryotic genome, I would like to infer that different software might perform differently. As I mentioned before, eukaryotic genome is hard to annotate due to the existence of introns and multiple splicing of genes. Prediction of multiple splicing might cause difference.

***
-------------------------------------------------
# 6. Mapping
## BWA. STAR
### * What percentage of your reads map back to your contigs? Why do you think that is?<br>
[result](https://github.com/dreamy326/Genome_Analysis_course/wiki/2.--Annotation#output)
from `*.final.out` for each pair of reads,Uniquely mapped reads % are over or around 80%, and multi-mapping reads rate are around 10%. so Overall the mapping rate is around 90%.
```
Uniquely mapped reads % |       87.68%
% of reads mapped to multiple loci |       10.06%
```

### * What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?<br>
One reason is that RNA reads mapped to multiple positions of the genome and STAR will ignore those reads. Multiple splicing of protein will also cause difficulty in mapping. Introns will cause gaps in the contigs and causing RNA reads not to map to these places. The deletion in the reference genome compared to the reads will causing the reads to be clipped. These problems usually happen in eukaryotes and not in prokaryotes.

### **What percentage of reads map to genes?<br>
from `*.final.out` for each pair of reads,Uniquely mapped reads % are over or around 80%, and multi-mapping reads rate are around 10%.

### * How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?<br>
for example of one.out `% of reads unmapped: too many mismatches |       0.00%; % of reads unmapped: too short | 2.26%`;
Those reads are either too short or because of other reasons, which means the RNA sequences might have low quality and multiple reads are mapped in the same position. Such questions are common for the eukaryotic genome.

### * What do you interpret from your read coverage differences across the genome?<br>
IGV check the mapping.bam result, and the coverage is the histogram above on the bam region, higher bar means higher coverage( IGV tutorial show how to check this)<br>
Those highly expressed genes have higher coverage than the less expressed genes. The coverage among the whole genome is different when it comes to expression data.

### **Do you see big differences between replicates?<br>
In our data, there are 3 biological replicates for each type simple(like 3 MK-fruits sample) . The mapping rates between them are almost no different and all values are around the same region.
--------------------------------------------------------
***
# 7. Post-mapping analyses
### * What is the structure of a SAM file, and how does it relate to a BAM file?<br>
SAM file includes tab-separated values which contain the header for the read and name & position of the read on the reference sequence. 
The BAM file is compressed from a SAM file and it stores the same data only could be read by computers(binary representation).

----------------------------------------------------
***
# 8. Read counting
## HTSeq
### * What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?<br>
we should do normalization before differential expression analysis, since these raw counts are not normal distribution.<br> 
we can see there are many 0 value counts match some gene, so may not most genes expressed.<br>
Whether a gene is expressed is depends on the threshold we choose. If we are going to conclude low-expressed genes in our analysis we could set a low threshold. As for a gene, a count of 0 value might exist in some samples which could because of leakage in the expression or failed to be sequenced, but if a gene is 0 count in all samples, it probably not expressed.<br>
There is no a clear threshold for how many counts would indicate a gene is expressed.


### * In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?<br>
skip

-----------------------------------------------------
***
# 9. Expression analyses
## DESeq2 
### * If your expression results differ from those in the published article, why could it be?<br>
we only use scaffold_11;
That could because of differences in dataset choosing, assemble, annotation or mapping. In this project, only a subset of original data has been used, which could cause leakage of genes because those genes are not included in the subset. During the genome assembly and annotation, using different tools and parameters could also cause differences in the genome. 


### * How do the different samples and replicates cluster together?<br>
see our result of Desque: clusters in [PCA plot](https://github.com/dreamy326/Genome_Analysis_course/wiki/3.-Differential-expression-analyses#pca) 

### * What effect and implications has the p-value selection in the expression results?<br>
In this project, a adjusted p-value  < 0.05 was chosen, which means there will be 5% of the possibility to be false when rejecting the null hypothesis and that is called false positive. 
The threshold of the p-value should depend on the stringency of the analysis, for example, a smaller p-value should be chosen when the conditions that are going to be compared have small differences.<br>
Lower p-value means it would be more likely that the differences in the expression results are caused by non-random effect.

### * What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?<br>
Q-value is the p-value that has been corrected by the FDR method, which is important for multiple testing to avoid false positives. Q-value could be used to determine the statistical significance.

### * Do you need a normalization step? What would you normalize against? Does DESeq do it?<br>
yes, we need normalization.Here, 
Raw counts from Htseq should be provided to DEseq2 directly without any normalizations. Then DEseq2 will perform the normalization itself, so the total number of reads will be the same in all samples and that makes the counts per gene become comparable in different samples.

### * What would you do to increase the statistical power of your expression analysis?<br>
The statistical power could be increased by adding more replicates or adding more reads. <br>
Adding reads could examine more low expressed genes but adding replicates will be better for all genes. <br>
The replicates could be technical replicates or biological replicates. Technical replicates could check and avoid mistakes in technology, for example, noise associated with the equipment and the protocols. Biological replicates could provide evidence of whether the experimental effect is sustainable under different biological variables, thus increasing the statistical power.

### * In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?<br>
skip