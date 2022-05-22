# 1. Compare Multiple assemblies using QUAST
refer to [Video1](https://www.youtube.com/watch?v=rLsEH2XIuIE)
## Concepts: N50, L50, NG50, LG50, NA50, NGA50 and Misassemblies
refer to [video 2](https://www.youtube.com/watch?v=ViXzKrQo25k)
### N50, L50 - assembly
<img width="942" alt="image" src="https://user-images.githubusercontent.com/90687628/168853482-0ac68971-4580-4098-92d7-53d834f6ed0f.png"><br>
### NG50, LG50 -genome
<img width="939" alt="image" src="https://user-images.githubusercontent.com/90687628/168854502-55d689fc-6631-49a5-898c-ffbaf55a7dce.png"><br>
* To campare with assemblys, NG50 is more meaningful than N50
### NA50,NGA50
<img width="903" alt="image" src="https://user-images.githubusercontent.com/90687628/168857804-2c7e6110-5f70-4a93-8178-99fb3e722d50.png"><br>
### Misassemblies
<img width="1008" alt="image" src="https://user-images.githubusercontent.com/90687628/168858716-c1053c10-c03d-4c41-9892-b61fed8d49b2.png"><br>
* note:
>if you have a good N50 or NG 50, but with much misassemblies, that' not good too.
>bigger N50 or NG50 is better.
## Check the QUAST plot 
refer to [video](https://www.youtube.com/watch?v=gm8PLsrL8z4)<br>
[QUAST manual](https://sourceforge.net/p/quast/wiki/Manual%201.1/)
### cumulative length plot of assembly with reference
* Cumulative length plot <br>
    This plot shows the growth rate of assemblies lengthes. The y-axis is the size of assembly and x-axis is the number of contigs in the assembly (from the largest one to the smallest one).

* Cumulative length (aligned contigs)<br>
   This plot is similar to Cumulative length plot but we plot only aligned contigs instead of contigs itself. If a contig has a misassembly with respect to the reference, we break the contig into smaller pieces. This plot could be created only if the reference is given.
>y-axis: the cumulative genome size corresponding how many contigs we count in x-axis<br>
>x-axis: the number of contigs (the index is from largest to smallest config, means we count the number of configs from larg to small one)

* this is a quite good plot.<br>
>the total sizes of assembly genome(red line) and reference genome(dash line) are identical at the higest point in y-axis, means they have same genome size. <br>
>if the red line is above on the dashed line, means maybe more contaminant in our assembly genome<br> 
>if the red line is below the dashed line, means maybe missing some genetic info in our assembly genome. <br>
<img width="638" alt="image" src="https://user-images.githubusercontent.com/90687628/168870116-2dd7f898-42f7-4600-9a66-d6227940e77a.png"><br>
### GC% plot of assembly with reference
* GC content plot<br>
    This plot shows a distribution of percent of GC among contigs. The x value shows the percent of GC (from 0 to 100) and the y value show the total number of bp in contigs with such GC content. Typically, the distribution is similar to the Gaussian distribution. <br>

* this a quite good plot. <br>
> the red line and dashed line are identically, they are tight. the compostion of GC in assembly and reference genome is much similar.<br>
> if there are any sort of bumping or splitting or separation, means the compostion of GC of assembly genome is different from reference, and maybe have more contamination or missing some part of genome. <br>

<img width="515" alt="image" src="https://user-images.githubusercontent.com/90687628/168870445-d1ba3cd3-a693-4b5b-82c7-7e7f62b2dccc.png">


----------------------------------------------------

# 2. Deseq for differential expression analysis
* how to do MA plot: [video](https://www.youtube.com/watch?v=OzNzO8qwwp0) and the corresponding [code](https://github.com/kpatel427/YouTubeTutorials/blob/main/runDESeq2.R)
* how to do PCA, MA plot, heatmap plot:[video1](https://www.youtube.com/watch?v=5z_1ziS0-5w)[video2](https://www.youtube.com/watch?v=ZjMfiPLuwN4), [code and report](https://github.com/ACSoupir/Bioinformatics_RNASeq/blob/master/Mouse_RNA_Seq_p53_genotoxic.md)
## Deseq results table
for example(this table not from our project):
```
res <- results( dds )
res

## log2 fold change (MAP): treatment OHT vs Control
## Wald test p-value: treatment OHT vs Control
## DataFrame with 4000 rows and 6 columns
##                 baseMean log2FoldChange   lfcSE    stat     pvalue      padj
##                 <numeric> <numeric> <numeric> <numeric> <numeric>
## ENSG00000000003 616.390   -0.04917        0.0868   -0.5667    0.57094    0.971
## ENSG00000000005 0.553     -0.08167        0.1658   -0.4927    0.62225    NA
## ENSG00000000419 305.400    0.10779        0.0945    1.1405    0.25410    0.973
## ENSG00000000457 184.341    0.00189        0.1196    0.0158    0.98742    0.879
## ENSG00000000460 208.305    0.44504        0.1371    3.2456    0.00117    0.250
```
* baseMean: the average of the normalized count values (will be the MA plot x-axis in our project), dividing by size
factors, taken over all samples.<br>
* log2FoldChange: effect size estimate.it tells us how much the gene’s expression seems to have changed in A condition in comparison to Control(reference) Condition B.(we can set the control condition or Deseq will set control alphabetically by default)<br>
* Pvalue:  <br>
* Padj:  Benjamini-Hochberg adjustment (BH-adjusted) p values. calculates for each gene an adjusted p value, which can solve the false positive problems.
* note： p values in res are NA (“not available”). This is DESeq’s way of reporting
that all counts for this gene were zero, and hence not test was applied. In addition, p values can be
assigned NA if the gene was excluded from analysis because it contained an extreme count outlier

## PCA understand
* simple PCA idea[video](https://www.youtube.com/watch?v=HMOI_lkzW08&t=5s)<br>

<img width="956" alt="image" src="https://user-images.githubusercontent.com/90687628/169706010-37da3fc0-5f04-43fd-b4ee-d64826282542.png">
<br>
<img width="509" alt="image" src="https://user-images.githubusercontent.com/90687628/169706065-28e03d2c-a708-48f0-a2d0-a60b9587e29c.png">
<img width="488" alt="image" src="https://user-images.githubusercontent.com/90687628/169706134-e76fcfd2-37cc-4c44-bfc1-ff89fe5042d2.png">

## heatmap understand
[vedio](https://www.youtube.com/watch?v=oMtDyOn2TCc)
