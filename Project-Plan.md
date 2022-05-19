# Overview of the project
## Goals
The goal of the project is to analyse the durian fruit data as same as the paper referenced.
### **research goals**
* producing a draft genome assembly of the Durio zibethinus Musang King cultivar
* producing a transcriptome assembly and examining differential expression of different plant organs from two different Durio zibethinus cultivars.

### **personal goals**
* Get familiar with modern bioinformatics tools
* Deeply understand the methods
* Re-evaluate the paper’s biological conclusions

## Type of sample
* For genome assembly: DNA of stalk in the Durio zibethinus Musang King cultivar.
* For transcriptome assembly and examining differential expression: RNA from different plant organs of the Musang King cultivar, including ripe fruit arils and stem, leaf, and roots; and RNA from ripe fruit arils of two other durian cultivars (Monthong and Puang Manee).

## Type of data
**genome assembly:**
* generating 18.3 million PacBio single-molecule long reads (average read length of 6.2 kb).
* using Illumina HiSeq 2500 to create Illumina reads for correcting error of the PacBio reads assembly.

**Transcriptome assembly and examining differential expression:**
* RNA-seq data (Illumina reads) from the different parts of the plant (leaf, root, stem and aril).

# Pipeline
<img width="255" alt="image" src="https://user-images.githubusercontent.com/90687628/169387977-8339bd37-3213-46e4-ace1-5d83744a8ee5.png"><br>
the black line means common process, grey line means didn't do but can try.

![V5_Genome analysis_pipeline](https://user-images.githubusercontent.com/90687628/169387790-69c9c29b-76e2-4abe-a317-312cb98388df.jpeg)





# Which analyses / softwares / running time
![image](https://user-images.githubusercontent.com/90687628/162439114-efa80766-c5db-4b6f-b834-8af6d898d7a5.png)



# Attention to checkpoints
![image](https://user-images.githubusercontent.com/90687628/160499082-abeb79c8-96f3-47f9-a0b2-bcf3023a3faf.png)


## Plan for long running times
The long running time will be the Genome assembly with Canu (estimated time 17h) and the RNA assembly with Trinity (estimated time 5.5h).
I plan to run them begin at start of a weekend or run over night.
And during the long running time, I will try to understand the following analysis and learn more about the software and prepare for next process.


# Data management plan
Keeping the metadata: Storing the metadata, usinh a spreadsheet like Excel.
Organizing working directory: Data and code should be separated; keep data files with unique and informative names; generate folders or file names that start with a number; data files, especially big data files, should be compressed.
All code written for this project will be hosted in GitHub.

