## Extending the PLINK QC pipeline to include basic population structure analysis

**Background**

The PLINK QC pipeline is comprised of three sub -pipelines:

1. `pipeline_qcplink_tasks1-5of20.py`
2. `pipeline_qcplink_tasks6-14of20.py`
3. `pipeline_qcplink_tasks15-20of20.py`

This guide will focus on extending the `pipeline_qcplink_tasks15-20of20.py` sub -pipeline


**Goal:** Run PCA (principal component analysis) to determine whether the cases and controls are from similar populations?

**Pipeline files needed to extend the PLINK QC pipeline**

1. `pipeline_qcplink_tasks15-20of20.py`
2. `pipeline_qcplink_tasks15-20of20_config.py`
3. `pipeline_qcplink_tasks15-20of20_stages_config.py`
4. `PlinkUserInput.py`

**Tasks to be added to the `pipeline_qcplink_tasks15-20of20.py` sub -pipeline**

1. Prunning the `qced_plink.{fam, bim, bed}` files to remain with a single SNP per LD (linkage disequilibrium) block
2. Extract the `.prune.in` SNPs
3. Run RCA

**Editing the `pipeline_qcplink_tasks15-20of20.py` (Ruffus pipeline)**

![pipeline_qcplink_tasks15-20_ruffus_excerpt1](https://cloud.githubusercontent.com/assets/8364031/9567168/7ba49ce6-4f21-11e5-981d-32a3236eb28a.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt2](https://cloud.githubusercontent.com/assets/8364031/9567221/215ee92e-4f23-11e5-87ae-c391e6b5249a.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt3](https://cloud.githubusercontent.com/assets/8364031/9567273/c2a4af84-4f24-11e5-95fe-7e36c325696c.png)
