This page contains all information relating to the dockerized pipeline. The dockerized version of the pipeline is able to run in any environment, with minimal setup. This is possible because all the functionality required by the pipeline is included in the docker container. When the pipeline is run, commands are executed through the container, not directly on the host system.

Note: ```$GWAS_ROOT``` is used to mean the root directory of the repository.

# Installing

The dockerized pipeline requires the following dependencies:

* Nextflow
* Docker

which must be installed before running the pipeline.

## Nextflow 

* To install Nextflow, run ```wget -qO- get.nextflow.io | bash``` which will download the Nextflow executable
to the current working directory. 
* Either add the current working directory to your ```$PATH```, or move the nextflow executable to a location which is already on your ```$PATH```.

## Docker 

Install docker by following the docker installation guide specific to your platform: [Docker Installation Guide](https://docs.docker.com/engine/installation/).

Once docker is installed, you will need to get the ```witsgwas```container, which can be done by typing ```docker pull robclucas/witsgwas:latest```.

# Running

Before you can run the pipeline, you'll need a dataset. Example data can be found here: [Gwas Example Data](https://drive.google.com/open?id=0B21RXx6fpsgPaW1UTjdibGpaZVk). 

To use the data with the default pipeline, move the example data __raw-GWA-data.(bim),(bed),(fam)__ to ```$GWAS_ROOT/gwasdata/plink```. 

Alternatively, to use your own data see [Configuration](#configuration).

You'll also need to make the output directory for plots, in ```$GWAS_ROOT/dockerized/scripts```. This is because the directory is empty and is hence removed by git. To add the directory, from ```$GWAS_ROOT/dockerized```, run:

```
mkdir scripts/qcplink_plots
```

To run the pipeline once nextflow and docker are installed, and the data is present, run the following commands:

```
cd $GWAS_ROOT/dockerized
nextflow witsgwas_dockerized_pipeline.nf
```

You will then see the pipeline run, and nextflow will print the status of the executed processes to the terminal.

__NOTE__: By default, the witsgwas pipeline uses the __local__ execution environment, which means that it will use whatever resources you have available, from where ever you run the pipeline (if you run the pipeline on the head node then all resources of __only__ the headnode will be used, if you run the pipeline using a laptop, it will use the laptop's resources). To change this, see the [Execution Specific](#execution-specific) section of the configuration section below.

# Configuration

## Pipeline specific 

Configuring the pipeline for your environment is simple. For pipeline specific configuration, the parameters defined in the first 80-90 lines of ```$GWAS_ROOT/dockerized/witsgwas_dockerized_pipeline.nf``` can be modified appropriately. The following is a brief overview of the parameters and the effects they have.

__params.docker_container:__ This is the name of the docker container to execute commands to. It is unlikely that this should change, however, if another container is to be used, specify the name here.

__params.dock_mpoint:__ The directory in the docker container at which to mount data and scripts. For the default __witsgwas__ container, changing this will have no effect, but may be useful if the pipeline is extended.

__params.plink_inputpath:__ The __relative__ (to where the executable is run) directory where the data files are. Either put data files in the default __gwasdata/plink__ directory, or change this variable to specify where the input data is.

__params.script_path:__ The __relative__ (to where the executable is run) directory to where the scripts are.

__params.plink_fname:__ The name of the plink input files (NOTE: This must not have the file extensions, so for the example data (raw-GWA-data.(bed),(bim),(fam)), use __raw-GWA-data__.

__params.high_ld_regions_fname:__ The name of the file which specifies information for high LD regions. This file must be present in the __params.plink_inputpath__ directory for the default pipeline.

__params.sexinfo_available:__ If there is sexinfo available for the pipeline. This can be true or false.

## Execution specific 

As mentioned above, the default executor is the __local__ executor, which is not ideal for clusters. This can be changed by modifying the nextflow config file, and then specifying the config file when running the pipeline.

NOTE: Nextflow will look for a file ```nextflow.config``` in the directory from which the pipeline is run. You can modify such a file if you don't want to specify the configuration when running. It is suggested to rather specify the configuration when running as the default __local__ executor can then be used for testing.

The ```GWAS_ROOT/dockerized/example_config.config``` is provided as an example configuration file for running the pipeline on a cluster. The specified configuration applies to the whole pipeline, you can additionally configure specific processes inside the nextflow script, if specific processes should have different computational resources.

To use the custom configuration, run ```nextflow witsgwas_dockerized_pipeline.nf -c example_config.config```.

For more information on nextflow execution and cofiguration, see: [Nextflow executors](http://www.nextflow.io/docs/latest/executor.html) and [Nextflow configuration](http://www.nextflow.io/docs/latest/config.html)

# Docker container 

The __witsgwas__ docker container is provided by default as it has all the necessary binaries to run the pipeline. The Dockerfile used to build the container is at ```$GWAS_ROOT/dockerfile_witsgwas_container/Dockerfile``` which can be modified as required and then used to build an updated container, if required.