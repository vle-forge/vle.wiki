This wiki is intented to give technical details for the [vle-project](http://www.vle-project.org/wiki/Main_Page).
The documentation concerns the version which is vle-1.1.

### VLE home

The VLE_HOME is a directory that contains log files, binaries of [VLE packages](wiki/VLE-Packages-for-vle-1.1). To get information on this directory and how to modify it; see [VLE_HOME page](wiki/VLE Home for vle 1.1).

### VLE packages

VLE provides packages for models, extensions, external libraries. The packages can be installed using an automatic download and install process. See the [VLE packages page](wiki/VLE Packages for vle 1.1).

Note that before vle-1.1, packages are used only for models 
(see [older or alternative versions](#wiki-olderversions) for more information.

### VLE ports

VLE provides port to other languages R, python. Works around matlab and java ports have been coducted but are not distributed for the moment. See pages [rvle](wiki/rvle for vle 1.1) and [pyvle](wiki/pyvle for vle 1.1)

### Compiler support

* g++
* mingw (under windows)

### Requirements

The dependencies of VLE are : 

* c++ compiler g++
* CMake cross plateform make
* boost libraries (date-time, serialization, filesystem, test, thread, program-options, regex, chrono, asio) 
* gtkmm libraries
* libarchive

### Bug reports

See the page [write patchs](wiki/patchs)

### Todo list

See the [Roadmap](wiki/roadmap)