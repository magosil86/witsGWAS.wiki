## Table of Software requirements for witsGWAS
 
| Software               | Version  |
|:---------------------- |:-------- |
| Admixture              | 1.21     |
| Affymetrix Power Tools |          |
| Eigenstrat             |          |
| Emmax                  |          |
| Perl                   | 5.10.1   |
| PLINK                  | 1.07     |
| PLINK                  | 1.9      |
| Python                 | >= 2.7.2 |
| R                      | >= 3.2.1 |
| Rubra                  | 0.1.5    |
| Ruffus                 | 2.2      |

**Note:** 
 1. The software listed above is already available on the WITS cluster through the gwaspipe module
 2. Rubra also takes care of the installation of Ruffus 2.2
 3. WITS cluster users need not apply any changes to Rubra's `cluster_job.py`

## Downloads
setup a way for users to have a copy of the repository in the home directories

### Changes that need to be made to Rubra's `cluster_job.py`

A comparison of the differences between Rubra's `cluster_job.py` and Rubra's `cluster_job.py edited for witsGWAS`

![cluster_job_diffchecker02092015_excerpt1](https://cloud.githubusercontent.com/assets/8364031/9631930/6a2b522e-5184-11e5-9a63-f91a59340e78.png)
![cluster_job_diffchecker02092015_excerpt2](https://cloud.githubusercontent.com/assets/8364031/9631931/7046d14c-5184-11e5-83f8-6bf98a8b267d.png)
![cluster_job_diffchecker02092015_excerpt3](https://cloud.githubusercontent.com/assets/8364031/9631936/7353ce62-5184-11e5-85ea-16f7d965b2b6.png)
![cluster_job_diffchecker02092015_excerpt4](https://cloud.githubusercontent.com/assets/8364031/9631939/75ab8b78-5184-11e5-93e7-f5840ea259f3.png)
![cluster_job_diffchecker02092015_excerpt5](https://cloud.githubusercontent.com/assets/8364031/9631941/77bcaf00-5184-11e5-976c-d24011ac2191.png)
![cluster_job_diffchecker02092015_excerpt6](https://cloud.githubusercontent.com/assets/8364031/9631944/7d17e4d8-5184-11e5-80e9-98067e3fdbd6.png)

### 2. Changes that need to be made to PBS Torque

added keep-completed flag **15 secs** to allow rubra time to catch completed jobs


### 3. Setting the environment 

witsGWAS uses a module called gwaspipe 
