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

See [extending pipelines](https://github.com/magosil86/witsGWAS/wiki/Extending-pipelines) for templates


**Reference:**

Clarke, G. et al. Basic statistical analysis in genetic case-control studies. Nature Protocols 6: 121-33, 2011

### Running `pipeline_assoc_testing.py`

**Pipeline files needed to run basic association testing**

1. `pipeline_assoc_testing.py`   
2. `pipeline_assoc_testing_config.py` 
3. `pipeline_assoc_testing_stages_config.py`
4. `AssocUserInput.py`


**Note:** The above files should be visible from the `witsGWAS/` directory


**Update the `AssocUserInput.py` in preparation for running the Association testing pipeline**

`cd witsGWAS/`

Edit the following variables in `AssocUserInput.py`

`emacs witsGWAS/AssocUserInput.py`


| Variables       | Description   | Value type    |
| :-------------  |:------------- |:------------- |
| projectname     | name of project as one word (e.g. RAW_GWA_DATA) | String | 
| author          | project author | String |
| sexinfo_available | Specifies whether sex information is available | Boolean |
| plink_binary_files | Path to PLINK binaries  | String |
| cut_maf         | Specifies maf cutoff  | Float |
| conf_int_cutoff | Specifies confidence intervals | Float |



![flowchart_assoc_smx](https://cloud.githubusercontent.com/assets/8364031/9566050/52134a72-4ef3-11e5-835d-b798fdf42e6c.png)


