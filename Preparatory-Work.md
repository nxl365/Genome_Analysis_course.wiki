## Use MobaXterm software in Windows system

## 1. Working on UPPMAX:
UPPMAX is Uppsala University’s computer cluster for large-scale computation and data storage.
To connect to UPPMAX from linux:<br>
`ssh -AX username@rackham.uppmax.uu.se `

## 2. Submit Check and Cancel Bash Jobs to Cluster :
`submit -M snowy job.sh `<br>
`squeue -M snowy -u username`<br>
`jobinfo -M snowy -u username`<br>
`scancel -M snowy -u username`

## 3. Working Directory Structure:
* An example of an appropriate working directory structure could be the following (note: ‘.gz’ files are compressed; file names followed by “->” are symbolic links):
<img width="506" alt="image" src="https://user-images.githubusercontent.com/90687628/168495625-3221bb8d-b011-4cd3-b61d-79b56737cfd6.png">

* So I create a main directory named Gnome_anaysis, three subdirectories named data, analyses, code. like below<br>

<img width="144" alt="image" src="https://user-images.githubusercontent.com/90687628/168495292-3a1af5a4-3db2-44af-9a51-700f93342dc4.png"><br>
<img width="757" alt="image" src="https://user-images.githubusercontent.com/90687628/168495562-6c639982-fa37-4ff8-93f1-12fad288512d.png"><br>
<img width="514" alt="image" src="https://user-images.githubusercontent.com/90687628/168495572-4ae31608-b7e1-48c2-86e9-b5124e4b924a.png">


## 4. Create Soft Link to My Directory:
The “raw data” you will use in your projects is stored in the project folder on UPPMAX `/proj/genomeanalysis2022/Genome_Analysis/4_Tean_Teh_2017/`<br>
These files are very big, so do not move/copy them to your home or they will use up a very
large part of the total disk space you have. Instead, create soft links to them using `ln -s`<br>

```
cd /proj/genomeanalysis2022/Genome_Analysis/4_Tean_Teh_2017           #check the raw data directory
cd /home/nanxi/Genome_anaysis/data/raw_data                           # my own raw_data directory
ln -s /proj/genomeanalysis2022/Genome_Analysis/4_Tean_Teh_2017 /home/nanxi/Genome_anaysis/data/raw_data/
```
![image](https://user-images.githubusercontent.com/90687628/168495218-8227d225-2760-49e3-be65-f9151e549f68.png)


## 5. Check the Raw Data:
* The `SRR*number` is SRA accessions. You'd better to keep data files with unique and informative names. The read files with which you will be working are named as their SRA accessions.
 
* raw data directory:<br>
(I only choose `scaffold_11` to analyse, then use all of these files followed by asterisk*)<br>
we have **trimmed DNA illumina short reads** & **DNA pacbio long reads**<br>
**some trimmed RNA illumina short reads** & **some untrimmed RNA illumina short reads**
* we can search this SRR accession number in NCBI, get the which type of sample they belong to
* we also can get which type of sample of Durio zibethinus in paper
```
Genome
├── illumina_data
│   ├── SRR6058604_scaffold_06.1P.fastq.gz
│   ├── SRR6058604_scaffold_06.1U.fastq.gz
│   ├── SRR6058604_scaffold_06.2P.fastq.gz
│   ├── SRR6058604_scaffold_06.2U.fastq.gz
│   ├── SRR6058604_scaffold_10.1P.fastq.gz
│   ├── SRR6058604_scaffold_10.1U.fastq.gz
│   ├── SRR6058604_scaffold_10.2P.fastq.gz
│   ├── SRR6058604_scaffold_10.2U.fastq.gz
│   ├── SRR6058604_scaffold_11.1P.fastq.gz **      Durio zibethinus Musang King fruit stalk  (forward reads)
│   ├── SRR6058604_scaffold_11.1U.fastq.gz
│   ├── SRR6058604_scaffold_11.2P.fastq.gz **      Durio zibethinus Musang King fruit stalk  (reverse reads)
│   └── SRR6058604_scaffold_11.2U.fastq.gz
├── pacbio_data
│   ├── SRR6037732_scaffold_06.fq.gz
│   ├── SRR6037732_scaffold_10.fq.gz
│   └── SRR6037732_scaffold_11.fq.gz  **           Durio zibethinus Musang King fruit stalk
└── transcriptome
    ├── trimmed
    │   ├── SRR6040092_scaffold_06.1.fastq.gz
    │   ├── SRR6040092_scaffold_06.2.fastq.gz
    │   ├── SRR6040092_scaffold_10.1.fastq.gz
    │   ├── SRR6040092_scaffold_10.2.fastq.gz
    │   ├── SRR6040092_scaffold_11.1.fastq.gz **   Durio zibethinus Musang King: leaf (forward)
    │   ├── SRR6040092_scaffold_11.2.fastq.gz **                                      (reverse)
    │   ├── SRR6040093_scaffold_06.1.fastq.gz
    │   ├── SRR6040093_scaffold_06.2.fastq.gz
    │   ├── SRR6040093_scaffold_10.1.fastq.gz
    │   ├── SRR6040093_scaffold_10.2.fastq.gz
    │   ├── SRR6040093_scaffold_11.1.fastq.gz **   Durio zibethinus Musang King: root (forward)
    │   ├── SRR6040093_scaffold_11.2.fastq.gz **                                      (reverse)
    │   ├── SRR6040094_scaffold_06.1.fastq.gz
    │   ├── SRR6040094_scaffold_06.2.fastq.gz
    │   ├── SRR6040094_scaffold_10.1.fastq.gz
    │   ├── SRR6040094_scaffold_10.2.fastq.gz
    │   ├── SRR6040094_scaffold_11.1.fastq.gz **   Durio zibethinus Musang King: aril 2 (forward)
    │   ├── SRR6040094_scaffold_11.2.fastq.gz **                                        (reverse)
    │   ├── SRR6040096_scaffold_06.1.fastq.gz
    │   ├── SRR6040096_scaffold_06.2.fastq.gz
    │   ├── SRR6040096_scaffold_10.1.fastq.gz
    │   ├── SRR6040096_scaffold_10.2.fastq.gz
    │   ├── SRR6040096_scaffold_11.1.fastq.gz **   Durio zibethinus Musang King: stem (forward)
    │   ├── SRR6040096_scaffold_11.2.fastq.gz **                                      (reverse)
    │   ├── SRR6040097_scaffold_06.1.fastq.gz
    │   ├── SRR6040097_scaffold_06.2.fastq.gz
    │   ├── SRR6040097_scaffold_10.1.fastq.gz
    │   ├── SRR6040097_scaffold_10.2.fastq.gz
    │   ├── SRR6040097_scaffold_11.1.fastq.gz **   Durio zibethinus Musang King: aril 3 (forward)
    │   ├── SRR6040097_scaffold_11.2.fastq.gz **                                        (reverse)
    │   ├── SRR6156066_scaffold_06.1.fastq.gz
    │   ├── SRR6156066_scaffold_06.2.fastq.gz
    │   ├── SRR6156066_scaffold_10.1.fastq.gz
    │   ├── SRR6156066_scaffold_10.2.fastq.gz
    │   ├── SRR6156066_scaffold_11.1.fastq.gz **   Durio zibethinus Monthong: aril 2 (forward)
    │   ├── SRR6156066_scaffold_11.2.fastq.gz **                                     (reverse)
    │   ├── SRR6156067_scaffold_06.1.fastq.gz
    │   ├── SRR6156067_scaffold_06.2.fastq.gz
    │   ├── SRR6156067_scaffold_10.1.fastq.gz
    │   ├── SRR6156067_scaffold_10.2.fastq.gz
    │   ├── SRR6156067_scaffold_11.1.fastq.gz **   Durio zibethinus Monthong: aril 3 (forward)
    │   ├── SRR6156067_scaffold_11.2.fastq.gz **                                     (reverse)
    │   ├── SRR6156069_scaffold_06.1.fastq.gz
    │   ├── SRR6156069_scaffold_06.2.fastq.gz
    │   ├── SRR6156069_scaffold_10.1.fastq.gz
    │   ├── SRR6156069_scaffold_10.2.fastq.gz
    │   ├── SRR6156069_scaffold_11.1.fastq.gz **   Durio zibethinus Monthong: aril 1 (forward)
    │   └── SRR6156069_scaffold_11.2.fastq.gz **                                     (reverse)
    └── untrimmed
        ├── SRR6040095_scaffold_06.1.fastq.gz
        ├── SRR6040095_scaffold_06.2.fastq.gz
        ├── SRR6040095_scaffold_10.1.fastq.gz
        ├── SRR6040095_scaffold_10.2.fastq.gz
        ├── SRR6040095_scaffold_11.1.fastq.gz **   Durio zibethinus Musang King: aril 1 (forward)
        └── SRR6040095_scaffold_11.2.fastq.gz **                                        (reverse)

```

## 6. Getting Familiar with Data
The data you will be working with comes from the NCBI Sequence Read Archive (SRA), a
repository of next-generation sequencing data. In order to avoid exceeding our space
allocations, we have downloaded, trimmed and, in some cases, subsampled these read files
for you. These files are named according to their SRA accession, which can also be found
on the paper. To learn more about your data you can follow the following steps:
* Go to the [NCBI-SRA](http://www.ncbi.nlm.nih.gov/sra) and search for the SRA accession of your samples. If you click on the entry of interest you can already start gathering, some information. Take some time to examine the page.
* Under ‘Study’, click on “All Runs”. This page will show all datasets related to the experiment. Inspect the information given on this page.
* Under “Download” click on “Runinfo Table”. This will download a file called SraRunTable.txt that contains information about the whole dataset (not the actual data)


