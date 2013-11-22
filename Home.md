This wiki is intented to give technical details for the [vle-project](http://www.vle-project.org/wiki/Main_Page).
The documentation concerns the current version which is vle-1.1-0-beta4. See [older or alternative versions](#wiki-olderversions) for specific informations.

### VLE home

The VLE_HOME is a directory that contains log files, binaries of [VLE packages](wiki/VLE Packages). To get information on this directory and how to modify it; see [VLE_HOME page](wiki/VLE_HOME).

Note that before vle-1.1. The location of VLE packages were the same so VLE_HOME contained both the source and the binaries packages.  

### VLE packages

VLE provides packages for models, extensions, external libraries. The packages can be installed using an automatic download and install process. See the [VLE packages page](wiki/VLE Packages).

Note that before vle-1.1, packages are used only for models 
(see [older or alternative versions](#wiki-olderversions) for more information.

### VLE ports

VLE provides port to other languages R, python. Works around matlab and java ports have been coducted but are not distributed for the moment. See pages [rvle](wiki/rvle) and [pyvle](wiki/pyvle)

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

### <a name="olderversions"/> Older and alternative versions

Versions that are mentionned on this wiki :
* current version, vle-1.1.0-beta4
* vle-dev, [see special page] (wiki/Special Page for vle dev)
* vle-1.0.3 [see special page] (wiki/Special Page for vle 1.0.3)
* vle-1.0-dev [see special page] (wiki/Special Page for vle 1.0 dev)

### Bug reports

See the page [write patchs](wiki/patchs)

### Todo list

See the [Roadmap](wiki/roadmap)