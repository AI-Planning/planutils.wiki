# Planner Singularity Images

Many planners are available as Singularity images. If you are familiar with
Docker, Singularity is a similar type of container software that is geared more
towards high-performance computing. Singularity has low overhead which makes it
suitable for experimental evaluations. 

## Installing Singularity

For the installation process, please follow the
[Singularity build instructions](https://github.com/sylabs/singularity/blob/master/INSTALL.md).

Singularity is developed to run on a Linux host system but there are
experimental ways to run it on
[macOS](https://github.com/sylabs/singularity/pull/2675) and
[Windows](https://github.com/sylabs/singularity/issues/4518). There is also the
option of
[running Singularity inside a virtual machine](https://sylabs.io/guides/3.5/admin-guide/installation.html#installation-on-windows-or-mac)
on such systems but this is not recommended for timing-critical experiments.

After the installation process, you can test your installation by downloading a minimal Linux container and printing its version:

```bash
    singularity exec library://alpine cat /etc/alpine-release
```

## Obtaining a Singularity Image

To run a planner with Singularity, you need its image file. For some planners you can get them precompiled, for others you need to build them from a recipe file. However you obtain the image,
it will create a file on your hard disk that is a self-contained version of the planner, including everything needed to run it.

### A) Images from Singularity Hub

[Singularity Hub](https://singularity-hub.org/) is a service that builds and hosts Singularity images. You can download a planner image like this:

```bash
    singularity pull --name downward.simg shub://aibasel/downward
```

### B) Images from Recipe Files

To build a Singularity image yourself, you need access to a recipe file. For
example, Singularity recipes for the participants of the IPC 2018 are available
from [the IPC 2018 website](https://ipc2018-classical.bitbucket.io/#planners).

You can then use Singularity to build the planner. Be aware that this step
requires root access. If you do not trust the source of the code and everyone
able to modify it, you should run this call isolated in a virtual machine
([example VM from the IPC](https://ipc2018-classical.bitbucket.io/misc/Vagrantfile)).

```bash
    wget https://bitbucket.org/ipc2018-classical/team47/raw/ipc-2018-seq-agl/Singularity
    sudo singularity build lapkt-bfws-preference.simg Singularity
```

## Running a Singularity Image

Once downloaded, the planner images acts like a binary on your system, i.e., you
can call them like any other binary and they will run with the access rights of
the user that called the process. They will also spawn processes in the same way
that running the same planner natively would.

The necessary command-line parameters depend on the planner. For example, Fast Downward
is a planning system, not a single planner, so it requires parameters to select a search method, heuristic, etc. However, all IPC planners use a common interface and can be called like this (except in the cost-bounded track where they take a fourth argument):

```bash
    ./planner.simg path/to/domain.pddl path/to/problem.pddl path/where/to/write/plan
```

Note that some planners require additional isolation or expect to run in a time limited setting. Refer to the next section for more advanced ways of running Singularity images.

### Advanced Options when Running a Planner

Some planners expect there to be a time or memory limit, others may create
temporary files that may become big. Some planner also require either absolute
or relative paths in the argument that passes in the PDDL files, and some expect
the PDDL file to be in the current working directory. The following call creates
two directories, a working directory `rundir` and a temporary directory
`tmpdir`, then limits each process to a time 30 minutes and a memory usage of 8
GiB. Note that these limits are per process, so a planner that runs multiple
processes (like all portfolio planners) can use 30 minutes in each process. More
detailed resource management requires process monitoring with cgroups.

```bash
    mkdir rundir
    mkdir tmpdir
    cp path/to/domain.pddl rundir
    cp path/to/problem.pddl rundir
    ABS_RUNDIR=$(realpath rundir)
    ABS_TMPDIR=$(realpath tmpdir)
    DOMAIN="$ABS_RUNDIR/domain.pddl"
    PROBLEM="$ABS_RUNDIR/problem.pddl"
    PLANFILE="$ABS_RUNDIR/sas_plan"
    ulimit -t 1800     # limit runtime to 30 minutes per process
    ulimit -v 8388608  # limit memory usage to 8 GiB per process
    ulimit -f 409600   # limit size of created files to 400 MiB per file
    ulimit -c 0        # switch off core dumps
    singularity run -C -B $ABS_TMPDIR:/tmp -H $ABS_WORK_DIR planner.simg $DOMAIN $PROBLEM $PLANFILE
```

## Writing your own Container Files

You can create your own Singularity recipes by following the example of the IPC
2018 planner, for example the
[demo submission](https://bitbucket.org/ipc2018-classical/demo-submission/raw/ipc-2018-seq-opt/Singularity).
Singularity images can be bootstraped from docker images, copying all files in
the docker image into the container. Afterwards, the two most relevant sections
in a recipe file are `%post` and `%runscript`. The former is executed inside the
container when the container is built and is responsible for installing all
dependencies and compiling the planner. The latter is called whenever the image
is run and is responsible for calling the actual planner with the command-line
arguments provided by the user.

For more detailed instructions, see the [Singularity documentation](https://sylabs.io/guides/3.5/admin-guide/configfiles.html).

### Keeping the Image Files Small

When creating a planner image, keep in mind that the users of that image might have to
move that file around within their compute cluster, or may want to compare a large number of planners. For these reasons, try to keep your planner image as small as possible. The following tricks can help with this:

1. **Delete unnecessary files.** For example, do not keep a copy of the repository or compiled object files around. You can delete all files other than the ones required to run the planner.

2. **Uninstall unnecessary software.** For example, after compilation your
   planner probably does not need `g++` anymore. Contrary to Docker images, it
   is not necessary to pack installing the software, using it, and uninstalling
   it into a single step, since Singularity doe not use layers as Docker does.
   Only the files remaining in the image at the end of the build count to image
   size.

3. **Use multi-stage builds.**
[Multi-stage builds](https://sylabs.io/guides/3.5/user-guide/definition_files.html#multi-stage-builds)
combine the two suggestions above. When the build is done in multiple stages,
the first stage can compile the planner and the second stage only copies the
relevant files from the first stage. The first stage is then discarded, so no
clean-up is necessary.

4. **Use small packages.** For example, install `python-minimal` instead of `python`.

4. **Use a small base image.** For example, consider using
[Alpine Linux](https://alpinelinux.org/) (2.7 MiB) instead of Ubuntu (26.8 MiB) as a base.
However, be aware that Alpine Linux uses
[musl instead of glibc](https://wiki.musl-libc.org/functional-differences-from-glibc.html). 

5. **Strip your binaries.** Compiled planners often contain debug symbols and other
information that is not required to run the planner. Using [strip](https://en.wikipedia.org/wiki/Strip_(Unix)) you can get rid of this without affecting the behavior of your binary.