##  -Pipeline for Sample and SNP QC using PLINK 
**(versions 1.07 and 1.9).**



This program implements a QC workflow for human GWAS analysis using PLINK binary files.

**Sample QC tasks include checking for:** 

1. discordant sex information
2. Individual missingness 
3. heterozygosity scores
4. relatedness

**SNP QC tasks include checking:**

1. minor allele frequencies 
2. SNP missingness 
3. differential missingness
4. Hardy Weinberg Equilibrium deviations

**Assumptions:**
Case -control status has been specified in the .fam file (phenotype info can be added using the --make-pheno flag in PLINK 1.9)

**Pipeline Options:**
For datasets missing sex info, the sexinfo_available variable in PlinkUserInput should be
set to False e.g. sexinfo_available = False 


**User interaction:**
To facilitate user interaction, the pipeline tasks have been grouped into smaller sub-pipelines.

1. `pipeline_qcplink_tasks1-5of20.py`
2. `pipeline_qcplink_tasks6-14of20.py`
3. `pipeline_qcplink_tasks15-20of20.py`

**Reference:**
Anderson, C. et al. Data quality control in genetic case-control association studies. 
Nature Protocols. 5, 1564-1573, 2010



### Running `pipeline_qcplink_tasks1-5of20.py`

**Pipeline files needed to run tasks 1-5**

1. `pipeline_qcplink_tasks1-5of20.py`   
2. `pipeline_qcplink_tasks1-5of20_config.py` 
3. `pipeline_qcplink_tasks1-5of20_stages_config.py`
4. `PlinkUserInput.py`

**Note:** The above files should be visible from the `witsGWAS/` directory

### Running `pipeline_qcplink_tasks6-14of20.py`

**Pipeline files needed to run tasks 6-14**

1. `pipeline_qcplink_tasks6-14of20.py`   
2. `pipeline_qcplink_tasks6-14of20_config.py` 
3. `pipeline_qcplink_tasks6-14of20_stages_config.py`
4. `PlinkUserInput.py`

**Note:** The above files should be visible from the `witsGWAS/` directory

### Running `pipeline_qcplink_tasks15-20of20.py`

**Pipeline files needed to run tasks 15-20**

1. `pipeline_qcplink_tasks15-20of20.py`   
2. `pipeline_qcplink_tasks15-20of20_config.py` 
3. `pipeline_qcplink_tasks15-20of20_stages_config.py`
4. `PlinkUserInput.py`

**Note:** The above files should be visible from the `witsGWAS/` directory

