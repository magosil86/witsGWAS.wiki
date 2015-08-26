## General pipeline structure

Each witsGWAS pipeline is made up of 4 core python scripts. These include:

`pipeline_name.py` (Ruffus pipeline)
* A listing of all the tasks to be carried out 

`pipeline_name_config.py` (Configuration file 1)
* Supplies the Ruffus pipeline with the location of the input data and library files (e.g. for Affymetrix QC)
* Specifies the log directory
* Supplies default Rubra settings to manage the Ruffus pipeline e.g. maximum parallelism of the pipeline and logging verbosity

`pipeline_name_stages_config.py` (Configuration file 2)
  
* Allocates cluster resources to tasks in the Ruffus pipeline, specifically:
 * amount of memory in GB
 * the name of the queue to submit jobs to e.g. (WitsLong or medium)
 * walltime i.e. the maximum allowed runtime for a task

*Note: Resource allocations are NOT fixed across all tasks, rather they vary from task -to- task*  

* `PipelineUserInput.py` (Configuration file 3)

* Allows the user to supply inputs to `pipeline_name_config.py` making the Ruffus pipeline interactive, these include:
 * project_name and author
 * QC cutoffs (e.g. for heterozygosity and missingness)
 * Locations of input files (.CEL files and plink binary files) and library files
 * Specifying the availability of sex info for checking differential missingness
 
## Diving in
detailed diagram of pipeline scripts

* `pipeline_name_config.py`
* `pipeline_name_config.py` 

```bash
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py userinput.py --style run
```



```bash
rubra pipeline_qcaffymetrix.py --config pipeline_qcaffymetrix_config.py  pipeline_qcaffymetrix_stages_config.py AffymetrixUserInput.py --end make_celfiles_binary --style flowchart
```
## **pipeline options** `--style`
### Print pipeline
### Visualize pipeline
### Run pipeline

rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py userinput.py --style run