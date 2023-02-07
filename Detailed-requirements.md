## Hardware

Should be installed on: 
* HPC CLuster (tested on Sun Grid Engine with Scientific Linux 7.2), or 
* High performance desktop PC (tested on Ubuntu 22.04.1 LTS). 

Storage needs: 
* Singularity containers: 3 GB.   
* Github repo with the [QSample server](https://github.com/proteomicsunitcrg/qsample-server): around 150MB. 
* Database: for 4000 sample files is around 80MB (it does not scale up fast at all). 

## Software

* [`Java`](https://www.java.com/en/download/)(`>=18.0`).
* [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (`>=22.04.4.5706`)
* [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/) (`>=3.2`). You can follow [this tutorial](https://singularity-tutorial.github.io/01-installation/).
 
## Permissions

Grant access to QSample website URL and port from the cluster's queue. For instance, http://your_server_ip:8099 (defined [here](https://github.com/proteomicsunitcrg/qsample-server/blob/master/src/main/resources/application.yml) at `server` > `port` section). This is mandatory as it's the pipeline's way to send processed data to the local database through an internal API.   