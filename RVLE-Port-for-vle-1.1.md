RVLE is a port of VLE on the software R. It offers the possibility to launch simulations of VLE models from R and to get results into the format of R structures. 

Table of content:

* [Get source code](#wiki-getsourcecode)
* [Install package for Linux](#wiki-rvlelinux)
* [Get binary for Win32](#wiki-getbinary)
* [Generate binary on Win32 (not recommended)](#wiki-generatervle)

###<a name="getsourcecode" /> Get source code

An archive of source code can be found on the [Download Page of vle-1.1](http://www.vle-project.org/wiki/VLE-1.1#Download) 

You can also get sources from  git repository 

    git clone https://github.com/vle-forge/rvle.git
    cd rvle/
    git checkout -b v1.1 origin/v1.1 

###<a name="rvlelinux" /> Install package for Linux

Get source code and read the README.rst file at the root of the directory.

###<a name="getbinary" /> Get binary for Win32

You can get Win32 binary of rvle on the [Download Page of vle-1.1](http://www.vle-project.org/wiki/VLE-1.1#Download)

###<a name="generatervle" /> Generate binary on Win32 (not recommended)

It is assumed that you used the standard procedure described [here] (Get-vle-from-sources-for-vle-1.1#buildwin32) to build vle. Use a MinGW shell, not that we use the windows prompt for vle .


    export PATH=/C/MinGW/msys/1.0/bin:/c/Program\ Files/R/R-3.1.0/bin/:/c/Rtools/bin:/c/gtkmm/bin:/c/natifvle/install/vle/bin:$PATH
    export PKG_CONFIG_PATH=/c/gtkmm/lib/pkgconfig:/C/MinGW/lib/pkgconfig:/c/natifvle/install/vle/lib/pkgconfig
    export BOOST_ROOT=/C/natifvle/install/boost

    R
    > install.packages("RUnit")
    > q()

    cd /c/natifvle/rvle
    ./autogen.sh
    ./configure
    cd ..
    R CMD INSTALL --build rvle
