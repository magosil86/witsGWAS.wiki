Got a question? Here are some common errors and potential solutions

To learn about witsGWAS updates, report bugs, get help beyond the FAQ page, suggest new features or just interact with other users, sign up to the witsGWAS-users google group. [witsGWAS-users](https://groups.google.com/forum/#!forum/witsgwas-users)

### Error messages

**Problem:** Task completed successfully statement is printed but still getting an `Error: command failed:` statement 

```bash
Starting qcplink tasks15-20of20 for project: SMX2 

Intermediate files and output will be stored in witsGWAS/projects/SMX2-qcplink-Magosi-2015-08-31_11-22-19/
Log dir is log_qcplink
Project author is Magosi

Run PCA on qced_plink_pruned.{fam, bim, bed} to determine whether the cases and 
 controls are from similar populations
stage = do_pca_on_pruned_qcedplink, jobID = 3193347
Error: command failed: bash ../../witsGWAS/runpca.sh qced_plink_pruned
Task 20.4 completed successfully 
```
**Recourse:** 
The task completed successfully statement just indicates that the job was successfully delivered to the cluster but it does **NOT** confirm that the command was successfully executed. Successful task completion is best confirmed by checking the presence of .Success files. Failed commands can be debugged by looking at **.e** files in the log directory.

--------

**Problem:** Getting,  TypeError: <lambda>() takes exactly 1 argument (2 given)


```bash
Current project directory /home/lerato/witsGWAS/projects/SMX2-qcplink-Magosi-2015-08-31_11-22-19/
Current working directory /home/lerato/witsGWAS/projects/SMX2-qcplink-Magosi-2015-08-31_11-22-19
Starting qcplink tasks15-20of20 for project: SMX2 

Intermediate files and output will be stored in /home/lerato/witsGWAS/projects/SMX2-qcplink-Magosi-2015-08-31_11-22-19/
Log dir is log_qcplink
Project author is Magosi

Writing out X chr SNPs to xsnps.{fam, bim, bed}
stage = find_xchr_SNPs, jobID = 3193333
Task 20.0 completed successfully 

Removing X chr SNPs
Traceback (most recent call last):
  File "/opt/exp_soft/python27/bin/rubra", line 9, in <module>
    load_entry_point('Rubra==0.1.5', 'console_scripts', 'rubra')()
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/Rubra-0.1.5-py2.7.egg/rubra/rubra.py", line 66, in main
    gnu_make_maximal_rebuild_mode=rebuildMode)
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 2680, in pipeline_run
    raise errt
ruffus.ruffus_exceptions.RethrownJobError: 
    
    Exceptions running jobs for
    
    'def pipeline_qcplink_tasks15-20of20_extended.remove_xchr_SNPs(...):'
    
    Original exception:
    
    Exception #1
    exceptions.TypeError(<lambda>() takes exactly 1 argument (2 given)):
    for pipeline_qcplink_tasks15-20of20_extended.remove_xchr_SNPs.Job = [qcplink.FindXchrSNPs.Success -> qcplink.RemoveXchrSNPs.Success]
    
    Traceback (most recent call last):
      File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 517, in run_pooled_job_without_exceptions
        return_value =  job_wrapper(param, user_defined_work_func, register_cleanup, touch_files_only)
      File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 447, in job_wrapper_io_files
        ret_val = user_defined_work_func(*param)
      File "pipeline_qcplink_tasks15-20of20_extended.py", line 237, in remove_xchr_SNPs
        runStageCheck('remove_xchr_SNPs', flagFile, SNP_qced_plink_bfiles, x_SNPs_bim)
      File "/opt/exp_soft/python27/lib/python2.7/site-packages/Rubra-0.1.5-py2.7.egg/rubra/utils.py", line 128, in runStageCheck
        status = runStage(stage, *args)
      File "/opt/exp_soft/python27/lib/python2.7/site-packages/Rubra-0.1.5-py2.7.egg/rubra/utils.py", line 140, in runStage
        commandStr = command(*args)
    TypeError: <lambda>() takes exactly 1 argument (2 given)
```

**Recourse:**
A typical error when developing pipelines, arising from discrepancies between the parameters submitted to runStageCheck in `pipeline_name.py` and the number of arguments stated in the corresponding command in `pipeline_name_stages_config.py`. Re -examine the `pipeline_name.py` and `pipeline_name_stages_config.py` files.

--------


**Problem:** Getting, No way to run job: Input file ['qced_plink_pruned.pca.eval'] does not exist

```bash
Current project directory /home/lerato/witsGWAS/projects/SMX2-qcplink-Magosi-2015-08-31_13-49-35/
Current working directory /home/lerato/witsGWAS/projects/SMX2-qcplink-Magosi-2015-08-31_13-49-35
Starting qcplink tasks15-20of20 for project: SMX2 

Intermediate files and output will be stored in /home/lerato/witsGWAS/projects/SMX2-qcplink-Magosi-2015-08-31_13-49-35/
Log dir is log_qcplink
Project author is Magosi

Traceback (most recent call last):
  File "/opt/exp_soft/python27/bin/rubra", line 9, in <module>
    load_entry_point('Rubra==0.1.5', 'console_scripts', 'rubra')()
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/Rubra-0.1.5-py2.7.egg/rubra/rubra.py", line 66, in main
    gnu_make_maximal_rebuild_mode=rebuildMode)
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 2561, in pipeline_run
    fill_queue_with_job_parameters(job_parameters, parameter_q, multiprocess, logger, verbose)
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 2406, in fill_queue_with_job_parameters
    for param in job_parameters:
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 2345, in parameter_generator
    raise errt
ruffus.ruffus_exceptions.RethrownJobError: 
    
    Exceptions generating parameters for
    
    'def pipeline_qcplink_tasks15-20of20_extended.do_twstats_on_pca_results(...):'
    
    Original exception:
    
    Exception #1
    ruffus.ruffus_exceptions.MissingInputFileError(    
        
        
        No way to run job: Input file ['qced_plink_pruned.pca.eval'] does not exist):
    for pipeline_qcplink_tasks15-20of20_extended.do_twstats_on_pca_results.
    
    Traceback (most recent call last):
      File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 2279, in parameter_generator
        check_input_files_exist (*param)
      File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/file_name_parameters.py", line 191, in check_input_files_exist
        "Input file ['%s'] does not exist" % f)
    MissingInputFileError:     
        
        
        No way to run job: Input file ['qced_plink_pruned.pca.eval'] does not exist
```


**Recourse:**
A dependency error that can arise when attempting to start running a pipeline from somewhere in the middle of the workflow rather than at the beginning. This can be addressed by ensuring that all the results files for previous tasks in the pipeline exist in the current directory. Another way around an input file error is to use touchfiles. 

* touch files:
 As far as possible, create empty files with the correct timestamp to make the pipeline appear up to date. See [Ruffus](http://www.ruffus.org.uk/tutorials/new_tutorial/command_line.html?highlight=touch%20files).

--------

**Problem:** Getting, /bin/sh: dot: command not found returned non-zero exit status 127

```bash
Current project directory projects/SMX2-qcplink-Magosi-2015-09-01_01-54-54/
Current working directory /home/lerato/witsGWAS/projects/SMX2-qcplink-Magosi-2015-09-01_01-54-54
Starting project SMX2

Intermediate files and output will be stored in projects/SMX2-qcplink-Magosi-2015-09-01_01-54-54/
Log dir is log_qcplink_tasks1-5of20
Project author is Magosi

Traceback (most recent call last):
  File "/opt/exp_soft/python27/bin/rubra", line 9, in <module>
    load_entry_point('Rubra==0.1.5', 'console_scripts', 'rubra')()
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/Rubra-0.1.5-py2.7.egg/rubra/rubra.py", line 73, in main
    no_key_legend=False)
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 2039, in pipeline_printout_graph
    extra_data_for_signal = t_verbose_logger(0, None, runtime_data))
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/graph.py", line 1065, in graph_printout
    raise subprocess.CalledProcessError(retcode, cmd + "\n" + "\n".join([result_str, error_str]))
subprocess.CalledProcessError: Command 'dot -Gsize='(11,8)'  -Tsvg < /tmp/tmpeQa0Lv.dot

/bin/sh: dot: command not found
' returned non-zero exit status 127
```

**Recourse:** (Specific to WITS cluster users)
An error that may arise when attempting to generate a flowchart from within cream. Flowcharts should be generated using worker nodes rather than cream as they (flowcharts) require the dot program. To use a worker node type the following command at the unix prompt: `ssh n13.core.wits.ac.za`

--------

**Problem:** Getting, Target task 'pipeline_qcaffymetrix.update_plink_phenotypes' is not a pipelined task in Ruffus. Have you mis-spelt the function name?

```bash
[lerato@cream-ce witsGWAS]$ rubra pipeline_qcaffymetrix.py --config pipeline_qcaffymetrix_stages_config.py pipeline_qcaffymetrix_config.py AffymetrixUserInput.py --style print
          _ _        ______        ___    ____  
__      _(_) |_ ___ / ___\ \      / / \  / ___| 
\ \ /\ / / | __/ __| |  _ \ \ /\ / / _ \ \___ \ 
 \ V  V /| | |_\__ \ |_| | \ V  V / ___ \ ___) |
  \_/\_/ |_|\__|___/\____|  \_/\_/_/   \_\____/ 
                                                

(C) 2015 Lerato E. Magosi, Scott Hazelhurst
http://magosil86.github.io/witsGWAS/
witsGWAS v0.1.0 is licensed under the MIT license. See LICENSE.txt
----------------------------------------------------------------
Current project directory projects/h3data_phase1-qcaffy-Magosi-2015-11-19_07-38-28/
path to celfiles.txt is /home/lerato/witsGWAS/projects/h3data_phase1-qcaffy-Magosi-2015-11-19_07-38-28/celfiles.txt
Current working directory /home/lerato/witsGWAS/projects/h3data_phase1-qcaffy-Magosi-2015-11-19_07-38-28
Starting project h3data_phase1

Intermediate files and output will be stored in projects/h3data_phase1-qcaffy-Magosi-2015-11-19_07-38-28/
Log dir is log_qcaffymetrix
Project author is Magosi

Traceback (most recent call last):
  File "/opt/exp_soft/python27/bin/rubra", line 9, in <module>
    load_entry_point('Rubra==0.1.5', 'console_scripts', 'rubra')()
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/Rubra-0.1.5-py2.7.egg/rubra/rubra.py", line 83, in main
    gnu_make_maximal_rebuild_mode=rebuildMode)
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 2099, in pipeline_printout
    target_tasks = task_names_to_tasks ("Target", target_tasks)
  File "/opt/exp_soft/python27/lib/python2.7/site-packages/ruffus-2.2-py2.7.egg/ruffus/task.py", line 1957, in task_names_to_tasks
    task_description, task_name))
ruffus.ruffus_exceptions.error_node_not_task:     
    
    
    Target task 'pipeline_qcaffymetrix.update_plink_phenotypes' is not a pipelined task in Ruffus. Have you mis-spelt the function name?
```

**Recourse:** The affyqc example dataset does NOT have phenotype data hence the end task should be specified in the rubra command e.g. 

```bash
rubra pipeline_qcaffymetrix.py --config pipeline_qcaffymetrix_stages_config.py pipeline_qcaffymetrix_config.py AffymetrixUserInput.py --end make_celfiles_binary --style print
```
and the `plink_phenotypes_cases` variable should be assigned an empty string e.g. `plink_phenotypes_cases = ''`