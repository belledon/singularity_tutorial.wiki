
## Introduction

First we'll need to lay down some common ground. If you think you know everything feel free to skip this section, nerd.

The reason you need to use a **container** is that your cluster may use a different operating system or does not want to deal with conflicting libraries (say needing `libfoo.10` vs `libfool.13`). A **container** is one of two popular methods for extending **environments**. An **environment** is a collection of libraries and binaries needed to run a particular application. The other popular method of extending an **environment** is a **virtual machine**(**VM**). Before I go into the differences, I would like to elaborate what a computer is. 

### The cake is not a lie
For the sake of this tutorial (equivalent to your parents saying "because I said so"), I will define a computer as comprising of three delicious layers: 
 1. File System
     Contains the ever precious **environment** that brought you here in the first place

 2. Operating System (OS)
    Manages housekeeping and access to applications in the File System

 3. Kernel
    Mediates between the OS and the systems resources: CPU, IO, ...
    
    
### Are we human or are we Singularity?

Now back to the difference between **VMs** and **containers**. A **VM** essentially replicates all three layers, hence the *virtual*. The benifit of this is that the **VM** need not worry about the particulars of the host's kernel. This is useful when trying do perform some cross-platform computing (say ubuntu on windows). However, there is a major drawback: virtualization of all three layers significantly taxes your host. You can imagine this would not be optimal on a cluster, were you could have an army of **VMs** eating up resources. 

Containers do not have this amount of overhead (or why would we be using one?). They do so by merely extending the File System by bypassing the OS and talking to the kernel directly. However, to do this, it must assume that the host is using a particular kernel. Thus most containers rely on a linux kernel (because thats what cool kids use). So really most containers allow you to have any particular flavor of linux on another flavor of linux for minimal cost (like those strange people who like pinapple on their pizza). 

> Don't drink too much koolaid:
>  You have to have an extra setup of you want to either run Singularity on a non-Linux machine (including Mac). This requires a **VM**.

Enter the new kid: Singularity
Why is it special? Their website does a better job of explaining it than I do but you're obviously not one for reading manuals.

1. Singulary prevents escalation

    Unfortunately for Nixon this means that the type of permissions you have outside of the container are what you have inside. In otherwords, if you have `sudo` on your host you will have `sudo` in the container and vice-versa.
    
2. Singularity is portable
    
    Unlike other containers *(such as Docker which we will get to later)*, the entire singularity environment exists on one file. Essentially this is like having a portal to a universe that you can copy over and over again, creating a multiverse for the inevitable event that you Kronenburg your first one. 
    
2. Singularity enables scientific reproducability
    
    You may not care about this but having your computational environment in a handy Singularity container allows researchers decades from now to run the identical setup you had. No more digging up deprecated libraries that required blood sacrifice to install. Your collegues can now quickly realize that you suck at science. 
    
### The blue pill

For the rest of this tutorial I will need you to hold the following commandments to your heart.

1. When you are modifying a container, you must treat it as a computer independent of your host
2. When you are executing programs via the container you must treat it as an application in your host

Don't worry if that doesn't make sense. Hopefully, by going through the paces, these principles will become more comfortable
