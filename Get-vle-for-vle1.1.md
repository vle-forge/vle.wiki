On this page you can see how to get sources of vle and how to build and install vle-1.1.
On Debian and Ubuntu, the documentation shows how to install without using the deb package system.
I you want to produce a deb package, read [this section](#wiki-debpackage)


### Get source code 
You can get sources from either the git repository 

    git clone https://github.com/vle-forge/vle.git
    cd vle/
    git checkout -b v1.1 origin/v1.1 

Or the source archive : 
* Download [vle-1.1](http://sourceforge.net/projects/vle/files/1.1/1.1.0-beta4/vle-1.1.0-beta4.zip/download vle-1.1.0-beta4.tar.gz)  on sourceforge
* decompress the archive (use ``tar xfz`` on linux and for example 7zip on windows)

### Build on Debian Sid  

    # install the dependencies
    sudo aptitude install cmake g++ libgtkmm-2.4-dev libglademm-2.4-dev libgtksourceviewmm-2.0-dev \
       libboost-dev libboost-serialization-dev libboost-date-time-dev libboost-filesystem-dev  \
       libboost-test-dev  libboost-regex-dev libboost-program-options-dev libboost-thread-dev \
      libboost-chrono-dev libarchive-dev libasio-dev libopenmpi-dev openmpi-bin
    # download and build VLE
    cd vle-1.1
    mkdir build
    cd build
    cmake -DWITH_GTKSOURCEVIEW=OFF -DWITH_GTK=ON -DWITH_CAIRO=ON -DWITH_MPI=ON \
          -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/usr ..
    make
    sudo make install


### Build on Ubuntu 12.04

    # install the dependencies
    sudo apt-get install cmake g++ libgtkmm-2.4-dev libglademm-2.4-dev libboost1.48-dev  \
         libboost-serialization1.48-dev libboost-date-time1.48-dev libboost-filesystem1.48-dev \
         libboost-test1.48-dev libboost-regex1.48-dev libboost-program-options1.48-dev         \
         libboost-thread1.48-dev libboost-chrono1.48-dev libattr1-dev liblzma-dev libacl1-dev  \
         libarchive-dev libcurl4-gnutls-dev nettle-dev libssl-dev openssl 
    # download and build VLE
    cd vle-1.1
    mkdir build
    cd build
    cmake -DWITH_GTKSOURCEVIEW=OFF -DWITH_GTK=ON -DWITH_CAIRO=ON -DWITH_MPI=ON \
          -DBUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=RelWithDebInfo              \
          -DCMAKE_INSTALL_PREFIX=/usr ..
    make
    sudo make install

### Build on Ubuntu 12.10

    # install the dependencies
    sudo apt-get install cmake g++ libgtkmm-2.4-dev libglademm-2.4-dev libboost1.49-dev  \
        libboost-serialization1.49-dev libboost-date-time1.49-dev libboost-filesystem1.49-dev \
        libboost-test1.49-dev libboost-regex1.49-dev libboost-program-options1.49-dev         \
        libboost-thread1.49-dev libboost-chrono1.49-dev libattr1-dev liblzma-dev libacl1-dev  \
        libarchive-dev libcurl4-gnutls-dev nettle-dev libssl-dev openssl 
     # build vle
     cd vle
     mkdir build
     cd build
     cmake -DWITH_GTKSOURCEVIEW=OFF -DWITH_GTK=ON -DWITH_CAIRO=ON -DWITH_MPI=OFF \
           -DBUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=RelWithDebInfo              \
           -DCMAKE_INSTALL_PREFIX=/usr ..
     make
     make install 

### <a name="debpackage" /> Building a Deb package (Ubuntu or Debian).

Rather than installing directly the binaries and include, you can buil a debian package. Replace :

     make
     make install 
   
with :

     make
     cpack -G DEB
     sudo  dpkg -i vle-1.1-Linux-i686.deb
     make install 

