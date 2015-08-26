
## Organization of the witsGWAS code base

witsGWAS

       |->  scripts projects 
 
                       |-> log_pipeline  

## General pipeline structure

Each witsGWAS pipeline is made up of 4 core python scripts. These include:

`pipeline_name.py` (Ruffus pipeline)
* A listing of all the tasks/jobs to be carried out 

`pipeline_name_config.py` (Configuration file no.1)
* Supplies the Ruffus pipeline with the location of the input data and library files (e.g. for Affymetrix QC)
* Specifies the log directory
* Supplies default Rubra settings to manage the Ruffus pipeline e.g. maximum parallelism of the pipeline and logging verbosity (ranges from: quiet, normal, chatty)

`pipeline_name_stages_config.py` (Configuration file no.2)
  
* Allocates cluster resources to tasks in the Ruffus pipeline, specifically:
 * amount of memory in GB
 * the name of the queue to submit jobs to e.g. (WitsLong or medium)
 * walltime i.e. the maximum allowed runtime for a task

*Note: Resource allocations are NOT fixed across all tasks, rather they vary from task -to- task*  

* `PipelineUserInput.py` (Configuration file no.3)

* Allows the user to supply inputs to `pipeline_name_config.py` making the Ruffus pipeline interactive, these include:
 * project_name and author (for record keeping)
 * QC cutoffs (e.g. for heterozygosity and missingness)
 * Locations of input files (.CEL files and plink binary files) and library files
 * Specifying the availability of sex info for checking differential missingness in the PLINK QC pipeline

## Putting it all together

A good way to get a sense of the pipeline is to display the pipeline visually in a flowchart

 * First, log in to a worker node on the cluster e.g. `qsub -I -q medium` and `cd` into the witsGWAS directory

 * Then, type the command below at the unix prompt

```bash
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --style flowchart
```
 * Finally, `cd` into `witsGWAS/projects/project_name` directory to view the newly generated flowchart


A more detailed view of the pipeline showing the exact inputs and output files as they pass through the pipelibe can be obtained by printing out all the jobs that will be run

*Note: there is no need to log into a worker node for this one*

 * First, `cd` into the witsGWAS directory
 * Next, type the command below at the unix prompt

```bash
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --style flowchart
```






To print a list of tasks and jobs which will be run in the pipeline
Finally, to run the pipeline, type the command below at the unix prompt 

## Viewing the fruits of our labour
### Results will be stored in the projects folder
### check log file for errors
### check that each task has an accompanying .Success file
### 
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