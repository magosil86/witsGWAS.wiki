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

**Understanding Ruffus pipeline tasks**

![pipeline_qcplink_tasks15-20_ruffus_excerpt8](https://cloud.githubusercontent.com/assets/8364031/9571141/36006e68-4f99-11e5-8e29-0b281e362206.png)

Ruffus pipeline tasks can be viewed as having four main sections:

1. Goal of the task is typically written in the form a -> b. 
This symbolizes the idea that file_a will be used to generate file_b

2. Ruffus decorators chain together the tasks in the pipeline and outline the order in which tasks should be carried out. 
 * The @transform decorator takes the **Output(s)** from a previous task and plugs them in as **Input(s)** for the next, thereby linking the two tasks together. 
 * The @follows decorator specifies task dependency e.g. instead of executing task5 after task4, @follows can be invoked to ensure that task5 will run after task3.

3. The main function (a regular python function) parses the inputs and outputs received from the @transform decorator, assigning the .Success file to the flagFile variable and other input and/or output values to their respective variables. Finally the main function name and the input and output variables required by the main function are passed to runStageCheck as parameters.

4. A call to runStageCheck prompts Rubra to generate a PBS shell script in order to send the job/task to the batch queue system (i.e. cluster).

See [Ruffus manual](http://www.ruffus.org.uk/tutorials/new_tutorial/introduction.html#new-manual-introduction)

**Keypoint:** Ruffus pipelines are modularized hence each task will only have one main function.

**Editing the `pipeline_qcplink_tasks15-20of20.py` (Ruffus pipeline)**

![pipeline_qcplink_tasks15-20_ruffus_excerpt1](https://cloud.githubusercontent.com/assets/8364031/9567168/7ba49ce6-4f21-11e5-981d-32a3236eb28a.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt2](https://cloud.githubusercontent.com/assets/8364031/9567221/215ee92e-4f23-11e5-87ae-c391e6b5249a.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt3](https://cloud.githubusercontent.com/assets/8364031/9567273/c2a4af84-4f24-11e5-95fe-7e36c325696c.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt4](https://cloud.githubusercontent.com/assets/8364031/9567909/5097b74e-4f3b-11e5-92be-c6fd3a1abb53.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt5](https://cloud.githubusercontent.com/assets/8364031/9568040/c60fc176-4f3e-11e5-9d4a-c027c134a632.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt6](https://cloud.githubusercontent.com/assets/8364031/9568071/95f0a1bc-4f3f-11e5-8493-940c5e06e567.png)

![pipeline_qcplink_tasks15-20_ruffus_excerpt7](https://cloud.githubusercontent.com/assets/8364031/9568091/68df9d44-4f40-11e5-997e-9c914730b8c6.png)

**Adding the new tasks**
