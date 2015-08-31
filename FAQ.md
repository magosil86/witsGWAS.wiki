# Dumela

Print statement success only confirms that the job was successfully sent to the server. The generation of a .Success file confirms that the command in the task PBS shell script was executed successfully
prompt this error then take a screen grab

Trigger missing inputs error, take a screen grab 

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