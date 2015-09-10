## Goal: Perform structure analysis

**Why:** 

1. Determine what the ethnic population of the dataset might be - PCA (Principal Component Analysis)
2. Determine whether the dataset might be admixed or have structure - Admixture


**Assumptions:**


**Using PCA to determine the likely ethnic population of the dataset**

1. Merge the dataset with hapmap 3 populations 

Yoruban (YRI), European (CEU), Chinese (CHB) hapmap3  datasets can be accessed [here]()

```
plink --bfile qced_dataset --geno 0.1 --bmerge hm3-pops/YRI.bed hm3-pops/YRI.bim hm3-pops/YRI.fam --make-bed --out qced_dataset_merge_y
```