## Writing a simple Ruffus pipeline

### To-do list
* Set a **single** goal for the pipeline
* Take pen and paper and sketch a flowchart of tasks to be carried out
* Select a pipeline style
* Use the **pipeline_quickstart** templates to build a witsGWAS pipeline

We will create a pipeline using the first five tasks of the PLINK QC pipeline to highlight the differences between the three pipeline styles (***Classic Ruffus, connect-by-flagFiles*** and ***mixed***)

To build a witsGWAS pipeline we will need the following files:
 * `pipeline_quickstart.py` (**ruffus pipeline**)
 * `pipeline_quickstart_config.py` (**pipeline config**)
 * `pipeline_quickstart_stages_config.py` (**pipeline stages config**)
 * `QuickstartUserInput.py` (**user input**)

Step1: Set out a single goal for the pipeline.

Our pipeline's goal will be to do preliminary QC on PLINK binaries (i.e. remove duplicates and check for discordant sex info)

Step2: Sketch out the pipeline tasks and their order of execution

![pipeline_quickstart6](https://cloud.githubusercontent.com/assets/8364031/9836635/9de633c6-5a18-11e5-9fd3-8065c7e1d508.png)

Step3: Select a pipeline style

### Building a ***classic Ruffus*** pipeline

**Key points to consider:**
classic ruffus pipelines are most useful when the outputs from the previous step will be directly used as inputs for the next step. Moreover, classic ruffus pipelines keep consistent filename prefixes. 



##### Editing `pipeline_quickstart.py`

###### pipeline overview

Provide a description of the pipeline in the pipeline overview section. We shall be building a pipeline called `pipeline_checkduplicates.py`

template: `pipeline_quickstart.py`

![pipeline_quickstart1](https://cloud.githubusercontent.com/assets/8364031/9836690/bfd06126-5a1a-11e5-8447-083e447f4d29.png)

our pipeline: `pipeline_checkduplicates.py`

![pipeline_quickstart5](https://cloud.githubusercontent.com/assets/8364031/9836700/fe5ea7c2-5a1a-11e5-819b-39823a314036.png)



###### pipeline imports

###### pipeline tasks

Building a ***connect-by-flagFiles*** pipeline

Building a ***mixed*** pipeline


