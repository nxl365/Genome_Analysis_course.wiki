# Overview of the project
## Goals
The goal of the project is to analyse the durian fruit data as same as the paper referenced.
### **research goals**
* producing a draft genome assembly of the Durio zibethinus Musang King cultivar
* examining differential expression: between different plant organs (non-fruit and fruit), between fruits from two Durio zibethinus cultivars (MK MT)
* producing a transcriptome assembly (extra task)

### **personal goals**
* Get familiar with modern bioinformatics tools
* Deeply understand the methods
* Re-evaluate the paper’s biological conclusions

## what Type of sample and data did the paper use
Genomic analysis:  Musang King fruit stalk<br>
Transcriptomic analysis:  3 Musang King fruit arils, 3 Monthong fruit arils, 3 Puang Manee fruit arils, 3 vegetative parts (stem, root, and leaf)  
<img width="420" alt="image" src="https://user-images.githubusercontent.com/90687628/170029560-573dd061-711f-4844-af90-8ebe4af89807.png">

## what Type of sample and data did we use
<img width="446" alt="image" src="https://user-images.githubusercontent.com/90687628/170029061-ad8d5fd9-47c7-4a94-8880-ada2dc909841.png">


# Pipeline
<img width="255" alt="image" src="https://user-images.githubusercontent.com/90687628/169387977-8339bd37-3213-46e4-ace1-5d83744a8ee5.png"><br>
marked 4 main sections with 4 different colors. black color means the common part, may not belong to any section.
the hollow line: we also can do that but not do.


![V6_Genome analysis_pipeline (1)](https://user-images.githubusercontent.com/90687628/170027780-618653bc-dee6-4355-9df9-dcc074eb8d17.jpeg)






# Which analyses / softwares / running time
these running time of tools we used are corrected after finishing the project, so these are the exact time each tool cost in the project!<br>
![image](https://user-images.githubusercontent.com/90687628/170052295-f28b5392-83e2-4348-a4d6-e3780a1835f2.png)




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
* See the [details](https://github.com/dreamy326/Genome_Analysis_course/wiki/Preparatory-Work#3-working-directory-structure) of our data management in the project .
* Upload in Github: all code, useful analysis results(which size is possible to be uploaded), description of steps in wiki

