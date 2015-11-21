
## Organization of the witsGWAS code base

![pipeline_directory_structure](https://cloud.githubusercontent.com/assets/8364031/9513230/65dea050-4c8d-11e5-86c5-94201f1b33ec.png)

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

## Connecting the Ruffus pipeline to the Server


![rubra_connects_ruffuspipeline_to_the_server](https://cloud.githubusercontent.com/assets/8364031/9565762/a64d01f0-4ee4-11e5-86d9-71490ae832c9.png) 


witsGWAS employs Rubra (a distributed bioinformatics pipeline system) to manage sending tasks to the server. For each task/job, Rubra generates a PBS Job script and sends it to the cluster. Importantly, Rubra waits courteously for the job to complete before sending another one.



## Putting it all together

A good way to get a sense of the pipeline is to display the pipeline visually in a flowchart

 * To generate a flowchart, type the commands below at the unix prompt

```bash
cd witsGWAS/
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --style flowchart
```

**Side note for WITS cluster users:** Need to log into a worker node on the cluster first, as flowcharts can't be generated from cream e.g. `ssh n13.core.wits.ac.za`

`qsub -I -q medium`

 * Then, `cd` into current project directory to view the newly generated flowchart. 

**Note:** Projects are named as follows: `projectname-pipeline-author-timestamp` e.g. `witsGWAS/projects/SLOTH-qcaffy-Magosi-2015-08-20_10-09-36/`

The diagram below shows an example of a typical flowchart. Specifically, it illustrates the flowchart for the Affymetrix QC pipeline.

![Affy flowchart](https://cloud.githubusercontent.com/assets/8364031/9478104/2ffdfa48-4b76-11e5-9363-ab33f1c0ae6e.png)  



A more detailed view of the pipeline showing the exact inputs and output files as they pass through the pipeline can be obtained by printing out all the jobs that will be run

*Note: there is no need to log into a worker node for this one*

 * First, `cd` into the witsGWAS directory
 * Next, type the command below at the unix prompt

```bash
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --style print
```


The diagram below shows an example of a typical pipeline printout. Specifically, it illustrates tasks in the Affymetrix QC pipeline.

![pipeline printout](https://cloud.githubusercontent.com/assets/8364031/9506847/b0b9ea46-4c4a-11e5-81cc-45bb31fae579.png)


Having inspected the pipeline we can now run the pipeline. Type the command below at the unix prompt

```bash
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --style run
```

The results of the pipeline run will be stored in the current project directory `witsGWAS/projects/projectname-pipeline-author-timestamp/`.

The screen grab below illustrates what the user sees when a pipeline run is in progress. Specifically, it displays the progress of tasks during an Affymetrix QC pipeline run.

![pipeline_run](https://cloud.githubusercontent.com/assets/8364031/9508407/64b21898-4c55-11e5-8612-e81c5787c91d.png)

**Key point:** Notice how we can run the pipeline, generate the pipeline flowchart and pipeline printout, just by varying the options supplied to the `--style` flag.

## Understanding the pipeline results

Check the pipeline results for incomplete tasks and errors.

The `log_pipeline/` directory has three types of files: `.e` (error file), `.o` (output files) and `.pbs` (PBS shell script)

 * PBS scripts

The pipeline generates a PBS bash script for each task. These can be useful for running tasks outside the pipeline. Furthermore, they can provide valuable insight when debugging failed pipeline runs.

 * `.o` (output files)
In addition to results in the project folder, some results are written to `.o` as well. Hence it always useful to check these.

 * `.e` (error files)
Successfully completed tasks should have a `.e` file size of zero

 * `.Success` (Flag files)
`.Success` files are generated for each completed task and facilitate checkpointing of the pipeline. They can be useful in tracing the source of a failed pipeline run as incomplete tasks will be missing flag files.

Inspect all the intermediate files generated during the pipeline run to ensure that the results are reasonable.


### plots
plots generated during the pipeline run are stored in the `pipeline_plots/` directory

## Repeating pipeline tasks

Repeat a single task

After running the pipeline and reviewing the results it is sometimes useful to re -run particular tasks with updated information e.g. (changing HWE or missingness cutoffs)

To re -run a single task, type the commands below at the unix prompt

```bash
cd witsGWAS/
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --force 'task_name' --rebuild fromend --style run
```

Repeat multiple tasks 

To re -run multiple tasks, type the commands below at the unix prompt

```bash
cd witsGWAS/
rubra pipeline_name.py --config pipeline_name_config.py pipeline_name_stages_config.py PipelineUserInput.py --force 'task1_name' 'task2_name' --rebuild fromend --style run
```

**Key point:** For all pipelines except `pipeline_qcplink_tasks6-14.py` and `pipeline_qcplink_tasks15-20.py`, repeating tasks requires an extra step

Edit the pipeline_name.py to specify the current project directory and circumvent the generation of a new project directory

```python
# comment out the statement below in your pipeline_name.py file
#SC.CURRENT_PROJECT_DIR = (os.path.join(SC.witsGWAS_PROJECTS_DIR, working_files['projectname']) + '-qcaffy-' + working_files['projectauthor'] + '-' + datetime.datetime.now().strftime('%Y-%m-%d_%H-%M-%S') + '/')

# uncomment the statement below and provide the absolute path to your current project directory
SC.CURRENT_PROJECT_DIR = ('/home/lerato/witsGWAS/projects/h3data-2015-08-10_13-11-32/')
```

Using `.pbs` files to repeat tasks

To repeat a task outside the pipeline, type the commands below at the unix prompt

An example using the PLINK QC pipeline

```bash
cd witsGWAS/projects/SMX-qcplink-Magosi-2015-08-29_04-22-35/
qsub log_qcplink_tasks1-5of20/generate_miss_het_plot.3191292.pbs
```

**Important:** Repeating tasks outside the pipeline i.e. with .pbs scripts does NOT produce .Success files

### Interrupting a running pipeline

Type `ctrl -c` at the unix prompt


### Explore available pipelines in witsGWAS
| [[Affymetrix QC pipeline]] | [[PLINK QC pipeline]] | [[Association testing pipeline]] | 



### Further reading
 * [Ruffus 2.6.3](http://www.ruffus.org.uk/index.html) 
 * [Ruffus 2.2](http://llew.org.uk/ruffus/tutorials/manual/manual_introduction.html)
 * [Rubra](https://github.com/bjpop/rubra)

**Tip:** Whilst Ruffus 2.2 is the version running on witsGWAS, Ruffus 2.6.3 has nicer documentation on the inner workings of Ruffus.


