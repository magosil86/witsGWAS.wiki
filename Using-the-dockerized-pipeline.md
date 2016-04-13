This page contains all information relating to the dockerized pipeline. The dockerized version of the pipeline is able to run in any environment, with minimal setup. This is possible because all the functionality required by the pipeline is included in the docker container. When the pipeline is run, commands are executed through the container, not directly on the host system.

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