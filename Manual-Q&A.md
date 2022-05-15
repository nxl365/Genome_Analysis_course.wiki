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
* How many reads have been discarded after trimming?
* How can this affect your future analyses and results?
* How is the quality of your data after trimming?
* What do the LEADING, TRAILING and SLIDINGWINDOW options do?

***
# 3.Genome Assembly
## DNA assembly(Canu. Pilon. RepeatMasker)
## RNA assembly(Trinity)
* What information can you get from the plots and reports given by the assembler (if you get any)?
* What intermediate steps generate informative output about the assembly?
* How many contigs do you expect? How many do you obtain?
* What is the difference between a ‘contig’ and a ‘unitig’?
* What is the difference between a ‘contig’ and a ‘scaffold’?
* What are the k-mers? What k-mer(s) should you use? What are the problems and
* benefits of choosing a small kmer? And a big k-mer?
* Some assemblers can include a read-correction step before doing the assembly.
* What is this step doing?
* How different do different assemblers perform for the same data?
* Can you see any other letter apart from AGTC in your assembly? If so, what are those?


***

# 4. Assembly evaluation
## QUAST
* What do measures like N50, N90, etc. mean? How can they help you evaluate the
* quality of your assembly? Which measure is the best to summarize the quality of
* the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
* How does your assembly compare with the reference assembly? What can have
* caused the differences?
* Why do you think your assembly is better/worse than the public one?
* When running metaQuast for a metagenome, it may happen that very few contigs
* map back to the reference genomes.
* Is this expected?
* Does that mean your assembly is bad? Why?


***
# 5. Annotation
## BRAKER. EggNOGmapper
* What types of features are detected by the software? Which ones are more reliable a priori?
* How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
* Why is it more difficult to do the functional annotation in eukaryotic genomes?
* How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
* How can you evaluate the quality of the obtained functional annotation?
* How comparable are the results obtained from two different structural annotation softwares?

***
# 6. Mapping
## BWA. STAR
* What percentage of your reads map back to your contigs? Why do you think that is?
* What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
* What percentage of reads map to genes?
* How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
* What do you interpret from your read coverage differences across the genome?
* Do you see big differences between replicates?

***
# 7. Read counting
## HTSeq
* What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?
* In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

***
# 8. Expression analyses
## DESeq2 
* If your expression results differ from those in the published article, why could it be?
* How do the different samples and replicates cluster together?
* What effect and implications has the p-value selection in the expression results?
* What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
* Do you need a normalization step? What would you normalize against? Does DESeq do it?
* What would you do to increase the statistical power of your expression analysis?
* In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?