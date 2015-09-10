##  -Pipeline for performing GWAS association analysis in PLINK 
**(versions: 1.07 and 1.9).**



This program implements an association workflow for human GWAS analysis using PLINK binary files.


**Association analysis tasks include:**


1. Permutation testing
2. Logistic regression with covariates from pca
3. Emmax - assoc testing


**Note:** 

This pipeline provides additional association testing features to the basic association and CMH testing available in pipeline_assoc_testing.py.


**Assumptions:**

This pipeline assumes the following QC steps have been carried out:

**Sample QC checking for:**

1. discordant sex information
2. missingness 
3. heterozygosity scores.
4. relatedness (IBD calculations)

**SNP QC checking for:**

1. minor allele frequencies 
2. SNP missingness 
3. differential missingness
4. Hardy Weinberg Equilibrium deviations.

**Divergent Ancestry:**

1. PCA to Exclude individuals showing divergent ancestry