    # install the dependencies
    sudo aptitude install cmake g++ libgtkmm-3.0-dev libgtksourceview-2.0-dev \
       libboost-dev libboost-serialization-dev libboost-date-time-dev libboost-filesystem-dev  \
       libboost-test-dev  libboost-regex-dev libboost-program-options-dev libboost-thread-dev \
       libboost-chrono-dev libarchive-dev libasio-dev

    # download and build VLE
    cd vle-1.3
    mkdir build
    cd build
    cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/usr ..
    make
    sudo make install