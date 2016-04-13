![witsgwas_banner2](https://cloud.githubusercontent.com/assets/8364031/9582190/13b1e182-5004-11e5-9336-8c030414e4bc.png)

witsGWAS is a simple human GWAS analysis workflow built at the [Sydney Brenner Institute](http://www.wits.ac.za/academic/research/sbimb/20747/wits_bioinformatics.html) for data quality control (QC) and basic association testing. It takes away the need for having to enter individual commands at the unix prompt and rather organizes GWAS tasks sequentially (facilitated via [Ruffus](http://www.ruffus.org.uk/)) for submission to a distributed PBS Torque cluster (managed via [Rubra](https://github.com/bjpop/rubra)). Furthermore, witsGWAS monitors (using flag files) the progress of jobs/tasks submitted to the cluster on behalf of the user, courteously waiting for one job to finish before sending another one. 

# Dockerized Pipeline

The pipeline has been "dockerized", simplifying the setup and execution of the pipeline. Using docker allows the pipeline to be run easily on any platform, since the pipeline is run through the docker container. See the link in the sidebar to the right for more information.

#Quick Wiki Navigation

| Overview | Setting up witsGWAS | Running pipelines | Extending pipelines | FAQ |
| --- | --- | --- | --- | --- | 
| ![](https://cloud.githubusercontent.com/assets/8364031/9459114/f4521e8a-4af7-11e5-9a60-0fb7d50152e6.png) | ![](https://cloud.githubusercontent.com/assets/8364031/9459170/c6f23438-4af8-11e5-9d81-c228dcc2e183.png) | ![](https://cloud.githubusercontent.com/assets/8364031/9459254/aefe7f66-4af9-11e5-94ba-706b4dabe97b.png) | ![](https://cloud.githubusercontent.com/assets/8364031/9459423/a4e640b6-4afb-11e5-8bcd-c0c466d22ead.png) | ![](https://cloud.githubusercontent.com/assets/8364031/9459724/f8805ae2-4afe-11e5-9c38-24450b637021.png) |
| [About witsGWAS](https://github.com/magosil86/witsGWAS/wiki/What-problem-does-witsGWAS-solve%3F) | [Getting started](https://github.com/magosil86/witsGWAS/wiki/Installing-witsGWAS) | [Running pipelines](https://github.com/magosil86/witsGWAS/wiki/How-witsGWAS-pipelines-work) | [Extending pipelines](https://github.com/magosil86/witsGWAS/wiki/Modify-an-existing-pipeline) | [Getting help] (https://github.com/magosil86/witsGWAS/wiki/witsGWAS-FAQ)
| What problem does witsGWAS solve? | Installing witsGWAS | A step-by-step guide with examples on running witsGWAS | A step-by-step guide on modifying witsGWAS pipelines and creating new ones| Trouble- shooting tips |


**Please see the sidebar on the right for a detailed view of the topics**.