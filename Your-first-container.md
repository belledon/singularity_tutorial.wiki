## Your first container

### Setting up
[http://singularity.lbl.gov/]:sing_website
Follow the installation instructions from their [website](sing_website). I would strongly recommend installing from source since there are frequent updates.

For Mac users, the **VM** `vagrant` is required.  I would recommend `Option 1` that uses the Singularity team's virtual box.  However, I would make one edit in the `VagrantFile`:
> Un-comment line 40 and include `config.vm.synced_folder "<container folder>", "/vagrant_data"`

The path `<container folder>` is the path on your local system (from now on referred to as host) where you have your containers. This edit allows `vagrant` to bind that path from your host to `/vagrant_data` within the VM.

### Babies and Bootstraps

![ZoomZoom](https://github.com/belledon/singularity_tutorial/blob/master/images/babies_and_bootstraps.png?raw=true)


Now that we have `singularity` installed (you can test this by running `singularity --version`), we can now get started with making our first container.

This is were we should go back to the first commandment:
> When you are modifying a container, you must treat it as a computer independent of your host

Yes, this means that whatever drivers, libraries, nuclear launch codes you have on your host will **NOT** interact the container unless you ask it to (remember please and thank you).

With the command `sudo singularity create <name>.img`, we generate an empty image.

```
$ sudo singularity create baby.img
Initializing Singularity image subsystem
Opening image file: baby.img
Creating 768MiB image
Binding image to loop
Creating file system within image
Image is done: baby.img
```

A usefull derivative is `sudo singularity create -s <size in MB> <name.img>` which allows the user to specify the size of the image (default is `768MB`)

```
$ sudo singularity create -s 1024 baby.img
Initializing Singularity image subsystem
Opening image file: baby.img
Creating 1024MiB image
Binding image to loop
Creating file system within image
Image is done: baby.img
```
We have now created a blank image, a canvas that we will pour our computational soul into and totally not be dissapointed when it doesn't like the same sports team we do. To do that we will need a boostrap file (also known as a singularity or definition file). This file is a simple bash file that describes the operating system, installed libraries, and persistent environmental variables. Below is an example cribbed from the singularity [docs](http://singularity.lbl.gov/quickstart) that is unorigonally called `Singularity`.


```
# Singularity
Bootstrap: docker
From: ubuntu:latest

%runscript
exec echo "The runscript is the containers default runtime command!"

%files
/home/crabby_patty/secret_recipe.txt /data/not_a_secret_recipe.txt

%environment
WHERESWALDO="/Ireland/Dublin/Merrion_Square_2011"
export WHERESWALDO

%labels
AUTHOR Thomas Anderson

%post
apt-get update 
apt-get -y install  python3 \
                    git \
                    wget
mkdir /data

%test
echo "Greetings, parental unit"
```


>Before we get into the details, I would like to emphasize that creating a new container is an iterative process as you may not know what all of the dependencies are when first starting out. Try an jam as much of the setup as possible into the definition file. This not only goes in line with Singularity's principle on reproducability but can also save you **allot** of time in case you need to remake your container (which you will). So as you mold you computational child, remember to update the definition file regularly.

#### Bootstrap mode and source
Time to break it down, in order of importance rather than appearance in the boostrap file. The first section is the header:
```
Bootstrap: docker
From: ubuntu:latest
```
The `Bootstrap` field determines the mode. For the most part you will probably be using :
1. `debootstrap`:
 This tells singularity that you are building from a mirror on a debian host. For other linux flavors see the Singularity examples [page](https://github.com/singularityware/singularity/tree/master/examples) on their github repo. 

2. `docker`:
    More on this in the next section but essentially it tells Singularity that you plan on useing an already-made Docker container.

The `From` field describes where the data for the container will be pulled from. If you are using `debootstrap`, this is a mirror url (see the github examples). If you are boostraping from `docker` this will be a Docker tag. 

#### Post
Now onto the `post` section. This describes the contents of the File System including additional libraries and directories. 
```
%post
apt-get update 
apt-get -y install  python3 \
                    git \
                    wget
mkdir /data
```

The following sections are optional but are listed in order of importance

#### Environment
```
%environment
WHERESWALDO="/Ireland/Dublin/Merrion_Square_2011"
export WHERESWALDO
```
These exports are done whenever the container is initialized. Singularity **does** import any environmental variables of the host but do not rely on this for settuping a global use case. 

For example, imagine that you have installed some handy-dandy video driver in the `%post` section and you want to make sure that its libraries get added to your path. You may be tempted to be a horrible human being and export the path on your host such as :

```bash
#!/bin/bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/path_to_driver_libraries
singularity run some_script.sh
```

DON'T do it, don't be bad parent. If you know that you want a variable available in all of your future use cases, then just include it in the `%environment` section. "What if I don't know the path I want to add before boostraping?" you make ask. We will go over the hands on section of container setup in [Singularity Shell](#singularity-shell) but just like additional dependencies, if you can, update your bootstrap file regularly. 

#### The command

Anxious to actually bootstrap your container? Me too. Here is the command
```
sudo singularity bootstrap baby.img Singularity
```
We require `sudo` because `bootstrap` modifies the container.