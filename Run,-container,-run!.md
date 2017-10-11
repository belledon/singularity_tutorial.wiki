Now that your child is all grown up, it must come to grips with adulthood; that it is not a special butterfly that can do anything it sets its heart to, rather just a cog in your computational machine. Likewise, you must transition from being a caring and attentive parent (via `shell`) to a rigid boss barking down orders (via `exec`).

# What goes in, should come out

Parenting metaphors aside, you should now see your container as an executable (or some function `f`) that takes in some input and returns some output. In general, both the input and the output should exist "outside" of the containers file-system. 

For example, say you want to run some `python` script, call `my_script.py` and the modules your scripts require are installed within the container (via `pip`), then you could just using the `exec` command as such:

```
singularity exec my_container.img python my_script.py
```

### Breaking it down

The above command can be split up into 3 components:
1. The singularity preamble: `singularity exec` 
- This just tells singularity that we wish to run exec. It requires to arguments which just happen to be the other two components.

2. The singularity container: `my_container.img`

3. The command to issue within the container: `python my_script.py`

## The chains that bind us

I could have mentioned this operation earlier (if you figured it out already, good for you, you smarty pants) but the bind flag, `-B`, allows us to tell the singularity environment parts of the host filesystem. By default, singularity will try to bind `$HOME` but on allot of HPCs, this isn't where the drama is. Below, we are binding a path from the host to a path in the container. 

```
singularity exec -B /host:/container my_container python my_script.py
```

> Note: As of singularity 2.3, the second path does not need to exist in the container 

### Breaking it down
There are two parts: the host path and the container path, respectively
1. The host path should be some path that contains all relevant data (both for input and output)
2. The container path will be where the host path will be bound to inside the container. Often, you would want the container path to have the same name as the host path such that file names do not have to be renamed. 

Now back to the big picture. Your regular usage of these containers should never require you to modify their contents (that's just wrong). You could still use the container interactively (and yes the bind flag works with `shell`), however, if you're on a HPC, your ultimate goal is probably to submit a bunch of jobs to your job manager. You have to get really good at being a crappy person and just seeing the container as a raw environment, a means to an end. 

For example, say you would like to have some exotic c++ executable and you have the source code in a folder called `my_source`. 
