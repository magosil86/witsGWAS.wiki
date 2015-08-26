
## Organization of the witsGWAS code base

witsGWAS

       |->  scripts projects 
 
                       |-> log_pipeline  

## General pipeline structure

The diagram below demonstrates the general witsGWAS pipeline structure, where each witsGWAS pipeline comprises 1 Ruffus pipeline and 3 configuration files. 


![how_witsgwas_works_diagram](https://cloud.githubusercontent.com/assets/8364031/9494200/07e2ce78-4c05-11e5-81cf-7722d2d74457.png)


These include:

**`pipeline_name.py`** (Ruffus pipeline)
* A listing of all the tasks/jobs to be carried out  


  
**`pipeline_name_config.py`** (Configuration file no.1)
* Supplies the Ruffus pipeline with the location of the input data and library files (e.g. for Affymetrix QC)
* Specifies the log directory
* Supplies default Rubra settings to manage the Ruffus pipeline e.g. maximum parallelism of the pipeline and logging verbosity (ranges from: quiet, normal, chatty)  



**`pipeline_name_stages_config.py`** (Configuration file no.2)  
* Allocates cluster resources to tasks in the Ruffus pipeline, specifically:
 * amount of memory in GB
 * the name of the queue to submit jobs to e.g. (WitsLong or medium)
 * walltime i.e. the maximum allowed runtime for a task

*Note: Resource allocations are NOT fixed across all tasks, rather they vary from task -to- task*   

 

* **`PipelineUserInput.py`** (Configuration file no.3)

* Allows the user to supply inputs to **`pipeline_name_config.py`** making the Ruffus pipeline interactive, these include:
 * project_name and author (for record keeping)
 * QC cutoffs (e.g. for heterozygosity and missingness)
 * Locations of input files (.CEL files and PLINK binary files) and library files
 * Specifying the availability of sex info for checking differential missingness in the PLINK QC pipeline

## Putting it all together

A good way to get a sense of the pipeline is to display the pipeline visually in a flowchart

 * First, log in to a worker node on the cluster e.g. `qsub -I -q medium` and `cd` into the witsGWAS directory

 * Then, type the command below at the unix prompt

```bash
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --style flowchart
```
 * Finally, `cd` into `witsGWAS/projects/project_name` directory to view the newly generated flowchart  


A more detailed view of the pipeline showing the exact inputs and output files as they pass through the pipeline can be obtained by printing out all the jobs that will be run

*Note: there is no need to log into a worker node for this one*

 * First, `cd` into the witsGWAS directory
 * Next, type the command below at the unix prompt

```bash
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --style flowchart
```

## Unpacking the details

### understanding the pipeline printout
### understanding the flowchart
### understanding the pipeline run results