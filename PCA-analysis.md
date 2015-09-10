## Performing structure analysis

**Why:** 

1. Determine what the ethnic population of the dataset might be - PCA (Principal Component Analysis)
2. Determine whether the dataset might be admixed or have structure - Admixture


**Assumptions:**


**Using PCA to determine the likely ethnic population of the dataset**

* Create a directory to store the merged dataset
```bash
mkdir qced_dataset-hm3
cd qced_dataset-hm3
```

* Merge the dataset with hapmap 3 populations 

  Yoruban (YRI), European (CEU), Chinese (CHB) hapmap3  datasets can be accessed [here]()

```
plink --bfile qced_dataset --geno 0.1 --bmerge hm3-pops/YRI.bed hm3-pops/YRI.bim hm3-pops/YRI.fam --make-bed --out qced_dataset_merge_y
```
**Note:** Setting the geno option at `--geno 0.1` ensures that we exclude SNPs having a call rate < 90%.

For more stringency the `--geno` option can be set as low as `--geno 0.02` thereby excluding SNPs with a call rate < 98% 