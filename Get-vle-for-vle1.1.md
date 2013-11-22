On this page you can see how to get sources of vle and how to build :


### Get source code 
You can get sources from either the git repository 

    git clone https://github.com/vle-forge/vle.git
    git checkout -b v1.1 origin/v1.1 

Or the source archive : [Download vle-1.1 on sourceforge](http://sourceforge.net/projects/vle/files/1.1/1.1.0-beta4/vle-1.1.0-beta4.zip/download vle-1.1.0-beta4.tar.gz)



### On linux Debian Sid  


    # install the dependencies
    sudo aptitude install cmake g++ libgtkmm-2.4-dev libglademm-2.4-dev libgtksourceviewmm-2.0-dev \
       libboost-dev libboost-serialization-dev libboost-date-time-dev libboost-filesystem-dev  \
       libboost-test-dev  libboost-regex-dev libboost-program-options-dev libboost-thread-dev \
      libboost-chrono-dev libarchive-dev libasio-dev libopenmpi-dev openmpi-bin
 
    # download and build VLE
    tar zxf vle-1.1-beta4.tar.gz
    cd vle-1.1-beta4
    mkdir build
    cd build
    cmake -DWITH_GTKSOURCEVIEW=OFF -DWITH_GTK=ON -DWITH_CAIRO=ON -DWITH_MPI=ON \
          -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/usr ..
    make
    sudo make install

coucou