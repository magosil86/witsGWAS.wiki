## - Pipeline for performing GWAS association analysis in PLINK (versions: 1.07 and 1.9)

This program implements an association workflow for human GWAS analysis using plink binary files.

**Association analysis tasks include:**

1. Basic plink association test
2. CMH association test - Association analysis, accounting for clusters

**Options:**

For datasets missing sex info, the sexinfo_available variable in PlinkUserInput should be set to False e.g. sexinfo_available = False

**Assumptions:**
Pipeline assumes the following QC steps have been carried out

Sample QC checking for:

1. discordant sex information
2. calculating missingness
3. heterozygosity scores
4. relatedness (IBD calculations)

SNP QC checking:

1. minor allele frequencies
2. SNP missingness
3. differential missingness
4. Hardy Weinberg Equilibrium deviations

Divergent Ancestry:

1. Exclusion of individuals showing divergent ancestry

**Customization:**
Pipeline can be extended in future to include:

1. Permutation testing
2. Logistic regression with covariates from pca
3. Emmax - assoc testing
4. Compute maximum independent set for visualization via Graphitz on Dot

See ![extending pipelines](https://github.com/magosil86/witsGWAS/wiki/Extending-pipelines) for templates




![flowchart_assoc_smx](https://cloud.githubusercontent.com/assets/8364031/9566050/52134a72-4ef3-11e5-835d-b798fdf42e6c.png)

