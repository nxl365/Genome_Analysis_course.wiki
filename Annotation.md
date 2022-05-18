# 04_RNA_Quality_control.1 (before trimming)
# FastQC
## process
* we were given trimmed and untrimmed RNA illumina short reads.<br>
Then use FastQC to check the quality of 2 untrimmed RNA reads files.
```
/untrimmed/
├── SRR6040095_scaffold_11.1P.fastq.gz   (here no Unparied, only has Paried)
├── SRR6040095_scaffold_11.2P.fastq.gz

```
* download *.html to check the result

## result
`SRR6040095_scaffold_11.1_fastqc.html`
<img width="484" alt="image" src="https://user-images.githubusercontent.com/90687628/168925149-7bf6636d-aed6-493c-9afd-d459dfe753ab.png">
`SRR6040095_scaffold_11.2_fastqc.html`
<img width="487" alt="image" src="https://user-images.githubusercontent.com/90687628/168925188-ff01542d-1b0e-477f-8a9d-120aafd97ba3.png">

# 05_RNA Trimming(processing)
# Trimmomatic
refer to [manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) and [chinese example](https://blog.csdn.net/I_LiYY/article/details/105533946)
## intro
* Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. These adapters can pose a real problem depending on the library preparation and downstream application.
* 
![image](https://user-images.githubusercontent.com/90687628/168927075-2d53a2a0-d225-479f-acca-3c7a785c5a42.png)
* for single end mode
```
java -classpath <path to trimmomatic jar> org.usadellab.trimmomatic.TrimmomaticSE [-threads <threads>] [-phred33 | -phred64] [-trimlog <logFile>] <input> <output> <step 1> ...
```
*  for paired end mode
```
java -classpath <path to trimmomatic jar> org.usadellab.trimmomatic.TrimmomaticPE [-
threads <threads>] [-phred33 | -phred64] [-trimlog <logFile>] [-basein <inputBase> | <input
1> <input 2>] [-baseout <outputBase> | <paired output 1> <unpaired output 1> <paired
output 2> <unpaired output 2> <step 1> ...
```
## process
### 1 input
Two untrimmed RNA reads files have been QC above.(paired end: forward & reverse
)
```
/untrimmed/
├── SRR6040095_scaffold_11.1P.fastq.gz   (here no Unparied, only has Paried)
├── SRR6040095_scaffold_11.2P.fastq.gz

```
### 2 parameter
* `PE`  
input forward and reverse illumins reads(specifies the data is paired-end) <br>
* `LEADING:3 `
remove low quality bases (bases with a quality of less than 3) from the beginning of read
* `TRAILING:3`
remove low quality bases (bases with a quality of less than 3) from the end of read
* `SLIDINGWINDOW:4:20`
scan the read with a 4 base window and cut when the average quality per base falls below 20
* `MINLEN:50`
drops the read if it's smaller than 50bp after the previous steps have been done

### 3 output
Providing a base file name using the `–baseout` flag: `RNA_short_trimmed.fq.gz`<br>
these 4 output files:<br>
```
├── RNA_short_trimmed_1P.fq.gz   # for paired forward reads
├── RNA_short_trimmed_1U.fq.gz   # for unpaired forward reads
├── RNA_short_trimmed_2P.fq.gz   # for paired reverse reads
└── RNA_short_trimmed_2U.fq.gz   # for unpaired reverse reads
```
## Result
use FastQC to check the 2 paired output trimmed files again (see next step).

# 06_RNA_Quality_control.2 (after trimming)
# FastQC
## process
* input
use FastQC to check the quality of 2 paired trimmedRNA reads files.
```
├── RNA_short_trimmed_1P.fq.gz   
├── RNA_short_trimmed_2P.fq.gz

```
* download 
2 `*.html` to check the result

## result
* `RNA_short_trimmed_1P_fastqc.html`
<img width="486" alt="image" src="https://user-images.githubusercontent.com/90687628/168929442-fc589b9e-9f6b-43e2-9b50-ae2f305dcf27.png"><br>
* `RNA_short_trimmed_2P_fastqc.html`
<img width="493" alt="image" src="https://user-images.githubusercontent.com/90687628/168929503-83e40b4c-8b00-4b58-94d3-588071747b3d.png"><br>
* The quality of these two end RNA short reads has been improved a lot after trimming compared with untrimmed, then the reads quality is good enough for further analysis.

# 09_Genome Assembly Masking
# RepeatMasker
[tutorial](https://biohpc.cornell.edu/doc/genome_2020_exercise2.html)
[manual](https://blaxter-lab-documentation.readthedocs.io/en/latest/builddatabase.html)
## intro
* RepeatMasker is a program that screens DNA sequences and detects
repeats and low complexity regions. In order to predict genes accurately in a
novel genome, the genome should be masked for repeats. 
* There are two types of masking on DNA sequences, softmasking (i.e. putting repeat regions into lower case letters and all other regions into upper case letters) and
hardmasking (i.e. replacing letters in repetitive regions by the letter N for
unknown nucleotide)

## process
### 1. use soft masking
### 2. create a specific repeat library
coz no repeat library for Durian, so create a specific repeat library
* BuildDatabase 
```
BuildDatabase -engine ncbi -name mydb seq.fa
```
* RepeatModeler

```
RepeatModeler -database mydb -engine ncbi -pa 32
```
### 3. RepeatMasker
then use the custom library to mask our genome<br>
* input
`DNA_pilon_out.fasta`
* `-xsmall `
soft masking
* `-lib mydb-families.fa` (certain my database file)<br>
after `RepeatModeler``RepeatModeler`, in the code running file, we can get mydb files below
<img width="743" alt="image" src="https://user-images.githubusercontent.com/90687628/168931953-f0db86b6-2c9b-4b8d-a5ef-3c641c90fd97.png">

### 4. another way(not appear in my code)
instead of creating our own repeat library, use the built-in repeat library in Augustus and choose a closely related species as the repeat library.

## result
* `DNA_pilon_out.fasta.masked`
![image](https://user-images.githubusercontent.com/90687628/168931792-e9ca343f-e4c6-4113-8769-802f1f519990.png)
```
>tig00000001_pilon
cggccgtcgtctgggtcatcgccggcggtggtcgctggtgatcgaaaaat
gccaaaatacttccagaagcgctcttcaatgcgctctttcaagatctgac
ctcttttttgtcgaaaacagcctcgatcagcgtagatcggggctcaaagt
ttctgttttcaattttttttgtttgttttgttgaagcaagactgatctat
ttttcttgcttttgcaggtagcttcgcgctgggttcctccctgaggggag
gactgtagtttatatatatttttttgtagttttttttttatttttgatag
aatctccccctcctttttctctgttttttttgcttcgctaagagctctat
ttatagaactccagccatatgcgtttggagggaaaggcatggggctcggt
cacgggatgtaaacacgagccctgtgctttttttattcatttctgtctta
tctggCGTTTGTCAACGGAAGGAGTAATTAGAGGGTGGAGGGTAGGGTCT
GGTAGCAGTGGCGTCGGGGACGGCACCACTACCATCTTTAATTTTTTTTA
TCTTCTGTTTTCTTTTTTTGGTATTTTTTGTTTATTTTTATTTTGTATTT
TGTTTTGTTTTTTGTATTATTTTTGGTATTTTTTTTTGTATTTCATATTT
TGTAATATTATTATTTTTATTTTATTTTTttttagacaaaaattgatgtc
tacagctgccctctttgcacattactgataattagtaatagagcaaagat

```
* `.tbl` 
>using RepeatModeler(bulid our own library) can have similar result compare to the paper result.<br>
>we got a higher value which is 47.99% repetitive regions(masked) of the genome.<br>
>A higher percentage of masked repeat regions in whole genome could decrease the difficulty of annotation but also cause loss of potential genes.
```
==================================================
file name: DNA_pilon_out.fasta      
sequences:           759
total length:   32799705 bp  (32799705 bp excl N/X-runs)
GC level:         30.84 %
bases masked:   15741304 bp ( 47.99 %)
==================================================
               number of      length   percentage
               elements*    occupied  of sequence
--------------------------------------------------
Retroelements         8849      9983356 bp   30.44 %
   SINEs:              112        25120 bp    0.08 %
   Penelope              0            0 bp    0.00 %
   LINEs:              291       146775 bp    0.45 %
    CRE/SLACS            0            0 bp    0.00 %
     L2/CR1/Rex          0            0 bp    0.00 %
     R1/LOA/Jockey       0            0 bp    0.00 %
     R2/R4/NeSL          0            0 bp    0.00 %
     RTE/Bov-B         122        34199 bp    0.10 %
     L1/CIN4           169       112576 bp    0.34 %
   LTR elements:      8446      9811461 bp   29.91 %
     BEL/Pao             0            0 bp    0.00 %
     Ty1/Copia        1975      2640563 bp    8.05 %
     Gypsy/DIRS1      6246      7017976 bp   21.40 %
       Retroviral        0            0 bp    0.00 %

DNA transposons       1872      1264178 bp    3.85 %
   hobo-Activator      295        88886 bp    0.27 %
   Tc1-IS630-Pogo        7         8008 bp    0.02 %
   En-Spm                0            0 bp    0.00 %
   MuDR-IS905            0            0 bp    0.00 %
   PiggyBac              0            0 bp    0.00 %
   Tourist/Harbinger    60        66866 bp    0.20 %
   Other (Mirage,        0            0 bp    0.00 %
    P-element, Transib)

Rolling-circles        476       293083 bp    0.89 %

Unclassified:        11214      3321271 bp   10.13 %

Total interspersed repeats:    14568805 bp   44.42 %


Small RNA:             157       186184 bp    0.57 %

Satellites:            203        67104 bp    0.20 %
Simple repeats:      10738       459939 bp    1.40 %
Low complexity:       3071       166189 bp    0.51 %
==================================================

* most repeats fragmented by insertions or deletions
  have been counted as one element
                                                      

RepeatMasker version 4.1.2-p1 , default mode
                                     
run with rmblastn version 2.11.0+
The query was compared to classified sequences in "mydb-families.fa"
FamDB: 

```

# 10_RNA mapping
# Star
[star manual](https://physiology.med.cornell.edu/faculty/skrabanek/lab/angsd/lecture_notes/STARmanual.pdf)<br>
also can refer to [here1](https://github.com/alexdobin/STAR)and [here2](https://hbctraining.github.io/Intro-to-rnaseq-hpc-O2/lessons/03_alignment.html)
## intro
* Spliced Transcripts Alignment to a Reference (STAR) is a fast RNA-seq read
mapper. It detects splice-junctions between exons and fusion reads.STAR is better than other aligners because it has higher accuracy and mapping speed, but it needs huge memory
* mapping RNA_reads(after trimmed) to assembly genome as reference (after masked )
## process
### 1. find the RNA reads need to be mapped in genome(we do scafflod_11 in this project)
* trimmed: 8 pairs of scaffolds has been trimmed, can be mapped directly
* untrimmed: 1 pair of, have done trimmed for these in step 05, then use the result of step 05 to be mapped
* we use total 9 paired end reads listed below (marked *)
```
└── transcriptome
    ├── trimmed
    │   ├── SRR6040092_scaffold_11.1.fastq.gz **
    │   ├── SRR6040092_scaffold_11.2.fastq.gz **

    │   ├── SRR6040093_scaffold_11.1.fastq.gz **
    │   ├── SRR6040093_scaffold_11.2.fastq.gz **

    │   ├── SRR6040094_scaffold_11.1.fastq.gz **
    │   ├── SRR6040094_scaffold_11.2.fastq.gz **

    │   ├── SRR6040096_scaffold_11.1.fastq.gz **
    │   ├── SRR6040096_scaffold_11.2.fastq.gz **

    │   ├── SRR6040097_scaffold_11.1.fastq.gz **
    │   ├── SRR6040097_scaffold_11.2.fastq.gz **

    │   ├── SRR6156066_scaffold_11.1.fastq.gz **
    │   ├── SRR6156066_scaffold_11.2.fastq.gz **

    │   ├── SRR6156067_scaffold_11.1.fastq.gz **
    │   ├── SRR6156067_scaffold_11.2.fastq.gz **

    │   ├── SRR6156069_scaffold_11.1.fastq.gz **
    │   └── SRR6156069_scaffold_11.2.fastq.gz **
    └── untrimmed

        ├── SRR6040095_scaffold_11.1.fastq.gz  (have been trimmed at step 05, see below)
        └── SRR6040095_scaffold_11.2.fastq.gz  (have been trimmed at step 05, see below)

```
[nanxi@rackham2 05_RNA_short_trim]$ 
├── RNA_short_trimmed_1P.fq.gz  **
├── RNA_short_trimmed_1U.fq.gz
├── RNA_short_trimmed_2P.fq.gz  **
└── RNA_short_trimmed_2U.fq.gz
```
### 2. Generating genome indexes
* the reference assembly genome after masked `DNA_pilon_out.fasta.masked` has to be indexed.<br>
* indexed reference genome output will be in `genome_index`


### 3. Running mapping jobs
* align the indexed reference genome in `genome_index` with the 9 forward and reverse trimmed illumina RNA reads<br>
* here we didn't use `for loop`, 
>since wanna use flag `--outFileNamePrefix `to create different prefix of output according to the SRRnubmer of each pair of reads and 
>and `--readFilesIn` : we use`*_scaffold_11.*` to input each pair of reads to output only one `.bam`


### 4. parameters
all parameters can be found in manual link above
* `--outSAMtype BAM Unsorted`
This ”unsorted” file can be directly used with downstream software such as HTseq, without the need of name sorting.
* `--outFileNamePrefix /path/to/output/dir/prefix`
STAR produces multiple output files. All files have standard name, however, you can change the file prefixes using
* `2-pass mapping`
I would recommend running STAR in the 2-pass mode. It does not increase the number of detected novel junctions, but allows to detect more splices reads mapping to novel junctions
* `--twopassMode` Basic option. 
To run STAR 2-pass mapping for each sample separately
* `--readFilesIn `sequences to be mapped
>single-end reads use a comma separated<br>
>e.g. --readFilesIn sample1.fq,sample2.fq,sample3.fq.<br>
>paired-end reads, space for read1 /space/ read2 <br>
>e.g.:-readFilesIn sample1read1.fq,sample2read1.fq  sample1read2.fq,sample2read2.fq<br>
* files (*.gz) use `--readFilesCommand zcat`    OR   `--readFilesCommand gunzip -c`
* `--genomeDir`
specifies path to the directory (henceforth called ”genome directory” where the genome indices are stored.

## Result
The mapping results will be used for the differential expression and annotation in later analyses.
### output
* 9 `*.bam` binary
STAR can output alignments directly in binary `BAM` format,like below
![image](https://user-images.githubusercontent.com/90687628/168935263-89d8904c-977e-4c90-9c3b-2fc96a034c1f.png)
```
^_<8B>^H^D^@^@^@^@^@<FF>^F^@BC^B^@4+<C5>}kئEqf<CB>A^\^NꅀQ@<87>hT^Df<9E><F3>^A^Ya^@<81>^Qf<80>a8#<C3>'<F3>^M|<C2>|3́<93>Q^T<A3>I\<90><EC><86>p<85>K^Q<^Dc^V<C1>^S<AE>^Ds<99>hЬ<AB>^K&Y7<B8>*<AE>D7"ESC^AMb\Ľ_x<AA><BA><FA><AE><FE><99>u<F9>1<C0>t?<DD><D5><D5><D5><D5>
<F7>]]<DD><EF><D1>+W?<
```
* 9 `*.final.out `  (upload to result)
check the  mapping quality results
Uniquely mapped reads % are over or around 80%, which is good. like below
```
 Started job on |       May 08 23:22:47
                             Started mapping on |       May 08 23:23:28
                                    Finished on |       May 08 23:23:54
       Mapping speed, Million of reads per hour |       102.68

                          Number of input reads |       741543
                      Average input read length |       199
                                    UNIQUE READS:
                   Uniquely mapped reads number |       650160
                        Uniquely mapped reads % |       87.68%
                          Average mapped length |       197.99
                       Number of splices: Total |       312612
            Number of splices: Annotated (sjdb) |       310798
                       Number of splices: GT/AG |       305659
                       Number of splices: GC/AG |       6025
                       Number of splices: AT/AC |       19
               Number of splices: Non-canonical |       909
                      Mismatch rate per base, % |       0.29%
                         Deletion rate per base |       0.02%
                        Deletion average length |       1.97
                        Insertion rate per base |       0.02%
                       Insertion average length |       1.82
                             MULTI-MAPPING READS:
        Number of reads mapped to multiple loci |       74621
             % of reads mapped to multiple loci |       10.06%
        Number of reads mapped to too many loci |       17
             % of reads mapped to too many loci |       0.00%
                                  UNMAPPED READS:
  Number of reads unmapped: too many mismatches |       0
       % of reads unmapped: too many mismatches |       0.00%
            Number of reads unmapped: too short |       16745
                 % of reads unmapped: too short |       2.26%
                Number of reads unmapped: other |       0
                     % of reads unmapped: other |       0.00%


```
