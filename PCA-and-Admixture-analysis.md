## Performing structure analysis

**Why?:** 

1. Determine what the ethnic population of the dataset might be - PCA 
2. Determine whether the dataset might be admixed or have structure - Admixture

**Note:** Merging datasets, as is required for PCA (Principal Component Analysis) requires frequent user intervention e.g. troubleshooting strand errors. As such, the commands for carrying out structure analysis have Not been incorporated into a pipeline, rather they are to be executed individually at a Unix prompt.


**Assumptions:**

Completion of sample QC checking for:

 * discordant sex information
 * calculating missingness
 * heterozygosity scores
 * relatedness (IBD calculations)

Completion of SNP QC checking:

 * minor allele frequencies
 * SNP missingness
 * differential missingness
 * Hardy Weinberg equilibrium deviations

**Tools:**

[Admixture](https://www.genetics.ucla.edu/software/admixture/), [Eigenstrat](http://genetics.med.harvard.edu/reich/Reich_Lab/Software.html), [Genesis](http://www.bioinf.wits.ac.za/software/genesis/) and [PLINK 1.9](https://www.cog-genomics.org/plink2/strat)

**Scripts:**
* runadmix.sh
* admix_cv.sh
* runpca.sh

**Data:**
* `YRI.bed YRI.bim YRI.fam`
* `CHB.bed CHB.bim CHB.fam`
* `CEU.bed CEU.bim CEU.fam`


**Phase1: Using PCA to determine the likely ethnic population of the dataset**

* Create a directory to store the merged dataset
```bash
mkdir qced_dataset-hm3
cd qced_dataset-hm3
```

* Merge the dataset with hapmap3 populations: Yoruban (YRI), Chinese (CHB) and European (CEU)

```
plink --bfile qced_dataset --geno 0.1 --bmerge YRI.bed YRI.bim YRI.fam --make-bed --out qced_dataset_merge_y
```
**Note:** Setting the geno option at **`--geno 0.1`** ensures that we exclude SNPs having a call rate < 90%.
For more stringency, the `--geno` option can be set as low as **`--geno 0.02`** thereby excluding SNPs with a call rate < 98%.

PLINK may complain about mis-matching SNPs and produce a **`qced_dataset_merge_y.missnp`** file

To rectify this we'll carry out a strand flip operation, but first we shall rename the **`qced_dataset_merge_y.missnp`** file as **`qced_dataset_merge_y1.txt`** so that it does not get over-written by future operations.

```bash
mv qced_dataset_merge_y.missnp qced_dataset_merge_y1.txt
```

```
plink --bfile qced_dataset --flip qced_dataset_merge_y1.txt --make-bed --out qced_dataset_merge_y1
```

Now that we've carried out the strand flip, we'll re-merge the output of the flip operation with the Yoruban dataset.

```
plink --bfile qced_dataset_merge_y1 --geno 0.1 --bmerge YRI.bed YRI.bim YRI.fam --make-bed --out qced_dataset_merge_y
```
**Option:**
If merge errors persist even after executing a strand flip, offending variants can be removed from the dataset **(use with CAUTION)**

```
plink --bfile qced_dataset_merge_y1 --exclude qced_dataset_merge_y.missnp --make-bed --out qced_dataset_merge_y2

#Re-merge after excluding SNPs
plink --bfile qced_smx_merge_y2 --geno 0.1 --bmerge YRI.bed YRI.bim YRI.fam --make-bed --out qced_smx_merge_y
```

Merge the `qced_dataset_merge_y` dataset with the Chinese (CHB) hapmap3 dataset

```
plink --bfile qced_smx_merge_y --geno 0.1 --bmerge CHB.bed CHB.bim CHB.fam --make-bed --out qced_smx_merge_yc
```

Merge the `qced_dataset_merge_yc` dataset with the European (CEU) hapmap3 dataset

```
plink --bfile qced_smx_merge_yc --geno 0.1 --bmerge CEU.bed CEU.bim CEU.fam --make-bed --out qced_smx_merge_yce
```

* Prune the `qced_dataset_merge_yce` dataset to reduce the number of markers per LD block

```
plink --bfile qced_dataset_merge_yce --indep-pairwise 50 10 0.2

plink --bfile qced_dataset_merge_yce --extract plink.prune.in --make-bed --out pruned_qced_dataset_merge_yce
```

Each SNP that has an R^2 value of greater than 0.2 with any other SNP within a 50-SNP sliding window (advanced by 10 SNPs each time) will be removed.

* Run PCA
```bash
bash runpca.sh pruned_qced_dataset_merge_yce
```

* Create a phenotype file
```bash
# Take a look at the .fam files
head pruned_qced_dataset_merge_yce.fam
head YRI.fam

# Extract the first two columns from the Yoruba .fam file
cut -f 1-2 -d \   YRI.fam | head
cut -f 1-2 -d \   YRI.fam | sed -e 's/\(.*\)/\1 YRI/' |  head
cut -f 1-2 -d \   YRI.fam | sed -e 's/\(.*\)/\1 YRI/' > pruned_qced_dataset_merge_yce.phe
less pruned_qced_dataset_merge_yce.phe

# Extract the first two columns from the Chinese .fam file
cut -f 1-2 -d \   CHB.fam | sed -e 's/\(.*\)/\1 CHB/' >> pruned_qced_dataset_merge_yce.phe
less pruned_qced_dataset_merge_yce.phe

# Extract the first two columns from the European .fam file
cut -f 1-2 -d \   CEU.fam | sed -e 's/\(.*\)/\1 CEU/' >> pruned_qced_dataset_merge_yce.phe
less pruned_qced_dataset_merge_yce.phe

# Extract the first two columns from our dataset `qced_dataset`
less ../qced_dataset.fam | head
cut -f 1-2 -d \   ../qced_dataset.fam | sed -e 's/\(.*\)/\1 familyID_prefix/' |  head
cut -f 1-2 -d \   ../qced_dataset.fam | sed -e 's/\(.*\)/\1 familyID_prefix/' >> pruned_qced_dataset_merge_yce.phe
less pruned_qced_dataset_merge_yce.phe
```

* That's it! We can now Visualize the PCA plot in [Genesis](http://www.bioinf.wits.ac.za/software/genesis/) 

**Phase2: Using the Admixture program to examine the dataset for structure**

* Run admixture with cross validation flag `--cv` for `K values (2,3,4,5,6 and 7)` to determine the ideal `k` for the dataset
```bash
mkdir admix
cd admix
bash admix_cv.sh pruned_qced_dataset_merge_yce
```

* Now, we look for the `k` with the lowest error value
```bash
grep -h CV log*.out
```

* Clean-up, move the .P, .Q and .log files to a new directory called admix_cv
```bash
mkdir admix_cv
mv *.P admix_cv
mv *.Q admix_cv
mv *.out admix_cv
```

* Re- run admixture, this time using the two `k's` with the lowest error values as **min** and **max** with the runadmix.sh script.
```bash
cd admix
bash runadmix.sh pruned_qced_dataset_merge_yce
```

* That's it! We can now Visualize the Admixture plot in [Genesis](http://www.bioinf.wits.ac.za/software/genesis/)