## Hardware

Should be installed on: 
* HPC CLuster (tested on Sun Grid Engine with Scientific Linux 7.2), or 
* High performance desktop PC (tested on Ubuntu 22.04.1 LTS). 

Storage needs: 
* The singularity containers: 3 GB.   
* The github repo with the QSample server: around 150MB. 
* Database: we have 4000 files in the system and the database is around 80MB (it does not scale up fast at all). 

## Software

* [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (`>=22.04.4.5706`)
* [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/) (you can follow [this tutorial](https://singularity-tutorial.github.io/01-installation/)).
* * Software: 
   * It should be installed in a Linux machine. I tested it with Centos7 and Ubuntu 22.04.1 LTS. 
   * The server part of the QSample installs everything that is needed (MySQL, AngularJS and Spring Boot frameworks). It also puts everything available at http://localhost:8099/. 
   * You can install the server in another VM if you want, for that you should only modifiy the URL and port ina config file. 
   * Java version at least 18.0.
   * Singularity at least 3.2.


## Permissions

Grant access to QSample website URL and port from the cluster's queue. For instance, http://your_server_ip:8099. This is mandatory as it's the pipeline's way to send processed data to the local database through an internal API.   








