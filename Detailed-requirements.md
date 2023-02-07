## Quick Start

1. Install [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (`>=22.04.4.5706`)

2. Install [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/) (you can follow [this tutorial](https://singularity-tutorial.github.io/01-installation/)).

3. Clone the pipeline: 

```bash
git clone https://github.com/proteomicsunitcrg/atlas.git
```
## Global System Requirements: 
- QSample Website: 
    - Desktop PC or VM with Linux/Windows x64 platform. 
    - Java >= 1.8.  
    - mysql-server >= 14.14.
    
- QCloud Pipeline: 
    - HPC Cluster running CentOS 7 x64. Do not install it in a desktop PC.
    - Grant access to QCloud Website URL and port from the cluster's queue. For instance, http://your_server_ip:8090 (see QCloud Website Installation section). This is mandatory as it's the pipeline's way to send processed data to the local database through an internal API.   
    - Singularity container >= 2.6.1.
    - Nextflow >= 20.01.0.5264.
    - At least 3GB free disk space.  

VIB questions: 

```
For hardware:
- do you know what space does the container take and at what pace does the mysql database scale up (how much space for 10, 100, 1000 files?
- what do you need in terms of processors and RAM to have the system run comfortably (without any hiccups)?
For software:
It should be a linux machine (any type of linux in particular?).
Does the image install mysql and all software to get the webpage on localhost working?
Can I also configure a webserver to be access QSample from another machine or the point is really to have everything in one machine?
```


* Container, around 150MB. 
* For almost 4000 files, 80 MB. 
* Only tested at HPC Cluster. 
* Linux Ubuntu and Centos7 and Ubuntu 22.04.1 LTS



* Hardware:
   * Space
       * The github repo with the QSample server: around 150MB. 
       * The singularity containers: 3 GB. 
       * Database: we have 4000 files in the system and the database is around 80MB (it does not scale up fast at all). 
    * Computational resources: 
       * The pipeline should be installed in a HPC Cluster or a high performance PC with more than 16 cores. I did not tested it with such a PC. Only with our cluster. 
       * At least 16GB of RAM. 
* Software: 
   * It should be installed in a Linux machine. I tested it with Centos7 and Ubuntu 22.04.1 LTS. 
   * The server part of the QSample installs everything that is needed (MySQL, AngularJS and Spring Boot frameworks). It also puts everything available at http://localhost:8099/. 
   * You can install the server in another VM if you want, for that you should only modifiy the URL and port ina config file. 
   * Java version at least 18.0.
   * Singularity at least 3.2.


OK, I see your point. So the question is: what kind of data would you send to the QSample? For what I observed, for samples with quite a lot of variable modifications we need the cluster. But if you regularly send data with up to three variable modifications I think that you can safely use a Desktop PC. I tested all the QSample system (pipeline+server) in a old laptop with Ubuntu and it worked (but slow). So I think that in a more powerfull Desktop PC it's going to work if you send files, as I said, up to 3 var. mods. So the workflows you will not able to use probably will we the ones with Phospho mods (STY), TMT and SILAC. However, for workflows like general proteome with DDA and DIA it will work fine. For this last case, the Desktop PC I think that should have at least 16GB RAM and 8 cores. What do you think? 