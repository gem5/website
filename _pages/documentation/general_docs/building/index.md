---
layout: documentation
title: Building gem5
doc: gem5 documentation
parent: building_extras
permalink: /documentation/general_docs/building
authors: Bobby R. Bruce
---

# Building gem5

## Supported operating systems and environments

gem5 has been designed with a Linux environment in mind. We test regularly
on **Ubuntu 22.04**, **Ubuntu 24.04**, and **Ubuntu 26.04** to ensure gem5
functions well in these environments. Though **any Linux based OS should function if the correct
dependencies are installed**. We ensure that gem5 is compilable with both gcc
and clang (see [Dependencies](#dependencies)  below for compiler version
information).

The requirements below apply to gem5 v26.0. It requires Python 3.10 or newer
and a C++20 compiler. For older releases, use the documentation and container
images matching that release.

If running gem5 in a suitable OS/environment is not possible, we have provided
pre-prepared [Docker](https://www.docker.com/) images which may be used to
compile and run gem5. Please see our [Docker](#docker) section below for more
information on this.

## Dependencies

gem5 supports [Ubuntu LTS releases](https://ubuntu.com/about/release-cycle)
that remain in standard support. The oldest
supported LTS sets ordinary dependency minimums, and dependencies from the
newest supported LTS must also work.

* **git 2.34+** : gem5 uses git for version control.
* **gcc**: gcc is used to compile gem5. We support GCC major versions 11
through 16.
* **Clang**: Clang can also be used. At present, we support Clang major
versions 14 through 22.
* **SCons** : gem5 uses SCons as its build environment. SCons 4.0 or greater
must be used.
* **Python 3.10+** : gem5 relies on Python development libraries. gem5 can be
compiled and run in environments using Python 3.10+.
* **Python venv and Tk 3.10+** (Optional): Python virtual environment and Tk
packages support Python tooling and optional graphical configuration tools.
* **zlib 1.2+** : gem5 uses zlib for compression support.
* **GNU m4 1.4+** : gem5 uses GNU m4 to generate libelf sources.
* **pkg-config 0.29+** (Optional): gem5 uses pkg-config to discover optional
libraries when they are installed.
* **libpng 1.6+** (Optional): libpng enables PNG framebuffer output.
* **elfutils libelf 0.186+** (Optional): libelf provides ELF development files
on Linux distributions.
* **Capstone 4.0+** (Optional): Capstone enables optional instruction
disassembly support.
* **HDF5 1.10+** (Optional): HDF5 enables optional HDF5 statistics output.
* **google-perftools 2.9+** (Optional): google-perftools provides tcmalloc,
which gem5 can link against for improved performance.
* **CMake 3.25+** (Optional): CMake is required when building the optional
DRAMSys integration.
* **Doxygen 1.9+** (Optional): Doxygen is used to generate source
documentation.
* **wget 1.21+** (Optional): wget is used by setup, Docker, and tutorial
download flows.
* **pydot 1.4+** (Optional): pydot enables optional dot graph generation.
* **mypy 0.942+** (Optional): mypy is used by Python type-checking and stub
generation tooling.
* **pre-commit 2.17+** (Optional): pre-commit runs gem5's local style and
commit hooks.
* **clang-format 14+** (Optional): clang-format is used by gem5's formatting
hook.
* **protobuf 3.12+** (Optional): The protobuf library is used for trace
generation and playback.
* **Boost 1.74+** (Optional): The Boost library is a set of general purpose C++
libraries. It is a necessary dependency if you wish to use the SystemC
implementation.

### Setup on Ubuntu 24.04 and 26.04

If compiling gem5 on Ubuntu 24.04, 26.04, or related Linux distributions, you may
install all these dependencies using APT:

```bash
sudo apt install build-essential scons python3-dev git pre-commit zlib1g zlib1g-dev \
    libprotobuf-dev protobuf-compiler libprotoc-dev libgoogle-perftools-dev \
    libboost-all-dev libhdf5-dev python3-pydot python3-venv python3-tk mypy \
    m4 libcapstone-dev libpng-dev libelf-dev pkg-config wget cmake doxygen clang-format
```

### Setup on Ubuntu 22.04

If compiling gem5 on Ubuntu 22.04, or related Linux distributions, you may
install all these dependencies using APT:

```bash
sudo apt install build-essential git m4 scons zlib1g zlib1g-dev \
    libprotobuf-dev protobuf-compiler libprotoc-dev libgoogle-perftools-dev \
    libboost-all-dev libhdf5-dev python3-pydot python3-venv python3-tk mypy \
    python3-dev libcapstone-dev libpng-dev libelf-dev pkg-config wget cmake \
    doxygen pre-commit clang-format
```

Ubuntu 22.04's CMake package is older than the 3.25 required by the optional
DRAMSys integration. For DRAMSys, use Ubuntu 24.04 or 26.04, or install CMake
3.25 or newer separately.

### Docker

For users struggling to setup an environment to build and run gem5, we provide
the following Docker images tagged for gem5 v26.0. Use a matching release tag
when reproducing a release build.

Ubuntu 26.04 with all optional dependencies:
[ghcr.io/gem5/ubuntu-26.04_all-dependencies:v26-0](
https://ghcr.io/gem5/ubuntu-26.04_all-dependencies:v26-0)
([source Dockerfile](https://github.com/gem5/gem5/blob/stable/util/dockerfiles/ubuntu-26.04_all-dependencies/Dockerfile)).

Ubuntu 24.04 with all optional dependencies:
[ghcr.io/gem5/ubuntu-24.04_all-dependencies:v26-0](
https://ghcr.io/gem5/ubuntu-24.04_all-dependencies:v26-0)
([source Dockerfile](https://github.com/gem5/gem5/blob/stable/util/dockerfiles/ubuntu-24.04_all-dependencies/Dockerfile)).

Ubuntu 24.04 with minimum dependencies:
[ghcr.io/gem5/ubuntu-24.04_min-dependencies:v26-0](
https://ghcr.io/gem5/ubuntu-24.04_min-dependencies:v26-0)
([source Dockerfile](https://github.com/gem5/gem5/blob/stable/util/dockerfiles/ubuntu-24.04_min-dependencies/Dockerfile)).

Ubuntu 22.04 with all optional dependencies:
[ghcr.io/gem5/ubuntu-22.04_all-dependencies:v26-0](
https://ghcr.io/gem5/ubuntu-22.04_all-dependencies:v26-0)
([source Dockerfile](https://github.com/gem5/gem5/blob/stable/util/dockerfiles/ubuntu-22.04_all-dependencies/Dockerfile)).

The following older images are intended for older gem5 releases whose tags
match the image tags. The Ubuntu 20.04 and 18.04 images are historical only
and are not recommended for current gem5 checkouts.

Ubuntu 22.04 with all optional dependencies:
[ghcr.io/gem5/ubuntu-22.04_all-dependencies:v23-0](
https://ghcr.io/gem5/ubuntu-22.04_all-dependencies:v23-0) ([source Dockerfile](
https://github.com/gem5/gem5/blob/v23.0.1.0/util/dockerfiles/ubuntu-22.04_all-dependencies/Dockerfile)).

Ubuntu 20.04 with all optional dependencies:
[ghcr.io/gem5/ubuntu-20.04_all-dependencies:v23-0](
https://ghcr.io/gem5/ubuntu-20.04_all-dependencies:v23-0) ([source Dockerfile](
https://github.com/gem5/gem5/blob/v23.0.1.0/util/dockerfiles/ubuntu-20.04_all-dependencies/Dockerfile)).

Ubuntu 18.04 with all optional dependencies:
[ghcr.io/gem5/ubuntu-18.04_all-dependencies:v23-0](
https://ghcr.io/gem5/ubuntu-18.04_all-dependencies:v23-0) ([source Dockerfile](
https://github.com/gem5/gem5/blob/v23.0.1.0/util/dockerfiles/ubuntu-18.04_all-dependencies/Dockerfile)).

To obtain a docker image:

```bash
docker pull <image>
```

E.g., for Ubuntu 24.04 with all optional dependencies:

```bash
docker pull ghcr.io/gem5/ubuntu-24.04_all-dependencies:v26-0
```

Then, to work within this environment, we suggest using the following:

```bash
docker run -u $UID:$GID --volume <gem5 directory>:/gem5 --rm -it <image>
```

Where `<gem5 directory>` is the full path of the gem5 in your file system, and
`<image>` is the image pulled (e.g.,
`ghcr.io/gem5/ubuntu-24.04_all-dependencies:v26-0`).

From this environment, you will be able to build and run gem5 from the `/gem5`
directory.

## Getting the code

```bash
git clone https://github.com/gem5/gem5
```

## Building with SCons

gem5's build system is based on SCons, an open source build system implemented
in Python. You can find more information about scons at <http://www.scons.org>.
The main scons file is called SConstruct and is found in the root of the source
tree. Additional scons files are named SConscript and are found throughout the
tree, usually near the files they're associated with.

Within the root of the gem5 directory, gem5 can be built with SCons using:

```bash
scons build/{ISA}/gem5.{variant} -j {cpus}
```

where `{ISA}` is the target (guest) Instruction Set Architecture, and
`{variant}` specifies the compilation settings. For most intents and purposes
`opt` is a good target for compilation. The `-j` flag is optional and allows
for parallelization of compilation with `{cpus}` specifying the number of
threads. A single-threaded compilation from scratch can take up to 2 hours on
some systems. We therefore strongly advise allocating more threads if possible.
However, compilation of gem5 is compute and memory intensive and increasing the
number of threads also increases memory usage. If using a machine with less
memory, it is recommended to use fewer threads (e.g. `-j 1` or `-j 2`).

This builds the simulator for the host. To build the `m5` utility and
`libm5.a` for use inside the simulated system, see
[Cross-compiling for a guest](/documentation/general_docs/m5ops/#cross-compiling-for-a-guest).

The valid ISAs are:

* ALL - recommended, as it has all ISAs and all Ruby protocols as of gem5 v24.1
* ARM
* NULL
* MIPS
* POWER
* RISCV
* SPARC
* X86

The valid build variants are:

* **debug** has optimizations turned off. This ensures that variables won't be
optimized out, functions won't be unexpectedly inlined, and control flow will
not behave in surprising ways. That makes this version easier to work with in
tools like gdb, but without optimizations this version is significantly slower
than the others. You should choose it when using tools like gdb and valgrind
and don't want any details obscured, but other wise more optimized versions are
recommended.
* **opt** has optimizations turned on and debugging functionality like asserts
and DPRINTFs left in. This gives a good balance between the speed of the
simulation and insight into what's happening in case something goes wrong. This
version is best in most circumstances.
* **fast** has optimizations turned on and debugging functionality compiled
out. This pulls out all the stops performance wise, but does so at the expense
of run time error checking and the ability to turn on debug output. This
version is recommended if you're very confident everything is working correctly
and want to get peak performance from the simulator.

These versions are summarized in the following table.

|Build variant|Optimizations|Run time debugging support|
|-------------|-------------|--------------------------|
|**debug**    |             |X                         |
|**opt**      |X            |X                         |
|**fast**     |X            |                          |

For example, to build gem5 on 4 threads with `opt` and with all ISAs:

```bash
scons build/ALL/gem5.opt -j 4
```

In addition, users may make use of the "gprof" and "pperf" build options to
enable profiling:

* **gprof** allows gem5 to be used with the gprof profiling tool. It can be
enabled by compiling with the `--gprof` flag. E.g.,
`scons build/ALL/gem5.debug --gprof`.
* **pprof** allows gem5 to be used with the pprof profiling tool. It can be
enabled by compiling with the `--pprof` flag. E.g.,
`scons build/ALL/gem5.debug --pprof`.

## Build with Kconfig

Please see [here](https://www.gem5.org/documentation/general_docs/kconfig_build_system/)

## Usage

Once compiled, gem5 can then be run using:

```console
./build/{ISA}/gem5.{variant} [gem5 options] {simulation script} [script options]
```

If you are building gem5 from a pre-compiled binary, gem5 can be run with the following command:

```console
gem5 [gem5 options] {simulation script} [script options]
```

Running with the `--help` flag will display all the available options:

```txt
Usage
=====
  gem5.opt [gem5 options] script.py [script options]

gem5 is copyrighted software; use the --copyright option for details.

Options
=======
--help, -h              show this help message and exit
--build-info, -B        Show build information
--copyright, -C         Show full copyright information
--readme, -R            Show the readme
--outdir=DIR, -d DIR    Set the output directory to DIR [Default: m5out]
--redirect-stdout, -r   Redirect stdout (& stderr, without -e) to file
--redirect-stderr, -e   Redirect stderr to file
--silent-redirect       Suppress printing a message when redirecting stdout or
                        stderr
--stdout-file=FILE      Filename for -r redirection [Default: simout.txt]
--stderr-file=FILE      Filename for -e redirection [Default: simerr.txt]
--listener-mode={on,off,auto}
                        Port (e.g., gdb) listener mode (auto: Enable if
                        running interactively) [Default: auto]
--allow-remote-connections
                        Port listeners will accept connections from anywhere
                        (0.0.0.0). Default is only localhost.
--interactive, -i       Invoke the interactive interpreter after running the
                        script
--pdb                   Invoke the python debugger before running the script
--path=PATH[:PATH], -p PATH[:PATH]
                        Prepend PATH to the system path when invoking the
                        script
--quiet, -q             Reduce verbosity
--verbose, -v           Increase verbosity
-m mod                  run library module as a script (terminates option
                        list)
-c cmd                  program passed in as string (terminates option list)
-P                      Don't prepend the script directory to the system path.
                        Mimics Python 3's `-P` option.
-s                      IGNORED, only for compatibility with python. don'tadd
                        user site directory to sys.path; also PYTHONNOUSERSITE

Statistics Options
------------------
--stats-file=FILE       Sets the output file for statistics [Default:
                        stats.txt]
--stats-help            Display documentation for available stat visitors

Configuration Options
---------------------
--dump-config=FILE      Dump configuration output file [Default: config.ini]
--json-config=FILE      Create JSON output of the configuration [Default:
                        config.json]
--dot-config=FILE       Create DOT & pdf outputs of the configuration
                        [Default: config.dot]
--dot-dvfs-config=FILE  Create DOT & pdf outputs of the DVFS configuration
                        [Default: none]

Debugging Options
-----------------
--debug-break=TICK[,TICK]
                        Create breakpoint(s) at TICK(s) (kills process if no
                        debugger attached)
--debug-help            Print help on debug flags
--debug-flags=FLAG[,FLAG]
                        Sets the flags for debug output (-FLAG disables a
                        flag)
--debug-start=TICK      Start debug output at TICK
--debug-end=TICK        End debug output at TICK
--debug-file=FILE       Sets the output file for debug. Append '.gz' to the
                        name for it to be compressed automatically [Default:
                        cout]
--debug-activate=EXPR[,EXPR]
                        Activate EXPR sim objects
--debug-ignore=EXPR     Ignore EXPR sim objects
--remote-gdb-port=REMOTE_GDB_PORT
                        Remote gdb base port (set to 0 to disable listening)

Help Options
------------
--list-sim-objects      List all built-in SimObjects, their params and default
                        values
```

## Using EXTRAS

The [EXTRAS](/documentation/general_docs/building/EXTRAS) scons variable can be
used to build additional directories of source files into gem5 by setting it to
a colon delimited list of paths to these additional directories. EXTRAS is a
handy way to build on top of the gem5 code base without mixing your new source
with the upstream source. You can then manage your new body of code however you
need to independently from the main code base.
