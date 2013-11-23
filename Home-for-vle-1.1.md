This is the home page for technical documentation of vle-1.1. For the other versions, see the [home page](Home).

### Get VLE
You can get vle from :
* binaries that are distributed on the [vle-project download page](http://www.vle-project.org/wiki/VLE-1.1). 
Installation process is given on the download page.
* or from sources : see [this page](Get-vle-from-sources-for-vle-1.1)

### External documentation
* see the [doxygen documentation] (http://www.vle-project.org/doxygen/dev/)

### Applications 

VLE provides three applications : [vle](vle-application-for-vle-1.1), [gvle](gvle-application-for-vle-1.1) and [mvle](mvle-application-for-vle-1.1). ``vle`` is required to simulate the models, ``gvle`` is the gui interface for dsigning models and ``mvle`` is required to use mpi for parallelising simulations. Note that a mpi library should be available for building ``mvle`` (see the building options of the [build page](Get-vle-from-sources-for-vle-1.1))

### VLE packages and distribution

VLE provides packages for models, extensions, external libraries. See the [VLE packages page](VLE-Packages-for-vle 1.1). For users, modeling consists in developping its own package.

In order to distribute your own packages you can provide a [distribution](Package-distribution-for-vle-1.1).
VLE offers the possibility to automatically download and install packages from distributions. 
The modeling extension and tools developped by the VLE development team are thus provided into the [VLE package distribution](VLE-Package-distribution-for-vle-1.1).

### VLE ports

VLE provides port to other languages R, python. Works around matlab and java ports have been coducted but are not distributed for the moment. See pages [rvle](wiki/rvle for vle 1.1) and [pyvle](wiki/pyvle for vle 1.1)

### Compiler support
Operating Systems supported by VLE are Linux/Unix and Windows. Compilers used to build VLE and VLE Packages are :
* g++ on Linux/Unix
* mingw on windows

### VLE home

The [VLE_HOME](VLE-Home-for-vle 1.1) is a directory that contains log files, binaries of [VLE packages](VLE-Packages-for-vle-1.1) and [configuration file](VLE-configuration-file-for-vle-1.1). You should not modify directly this directory unless you know what you are doing.

### Requirements

The dependencies of VLE are : 

* c++ compiler g++
* CMake cross plateform make
* boost libraries (date-time, serialization, filesystem, test, thread, program-options, regex, chrono, asio) 
* gtkmm libraries
* libarchive

