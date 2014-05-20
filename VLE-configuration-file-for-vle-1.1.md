The VLE configuration file provides preferences that users can set.
You can find this file into the [VLE_HOME directory](VLE-Home-for-vle-1.1) : <tt>VLE_HOME/vle.conf</tt>.
There are shared for all the projects on your computer.
Each line represents one preference, the format is the following <tt>variable=value</tt> 
The difference preferences are listed below : 

    gvle.editor.auto-indent=1
    gvle.editor.font=Monospace 10
    gvle.editor.highlight-brackets=1
    gvle.editor.highlight-line=1
    gvle.editor.highlight-syntax=1
    gvle.editor.indent-on-tab=1
    gvle.editor.indent-size=4
    gvle.editor.show-line-numbers=1
    gvle.editor.show-right-margin=1
    gvle.editor.smart-home-end=1
    gvle.graphics.atomic-color=
    gvle.graphics.background-color=
    gvle.graphics.connection-color=
    gvle.graphics.coupled-color=
    gvle.graphics.font=Monospace 10
    gvle.graphics.font-size=10
    gvle.graphics.foreground-color=
    gvle.graphics.line-width=3
    gvle.graphics.selected-color=
    gvle.packages.auto-build=1
    vle.daemon.hosts=localhost
    vle.daemon.ports=8001
    vle.daemon.processes=1
    vle.packages.build=cmake --build '%1%'  --target all
    vle.packages.clean=cmake --build '%1%' --target clean
    vle.packages.configure=cmake -DCMAKE_INSTALL_PREFIX='%1%' -DWITH_DOC=OFF -DWITH_TEST=ON -DWITH_WARNINGS=ON -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
    vle.packages.install=cmake --build '%1%' --target install
    vle.packages.package=cmake --build '%1%' --target package_source
    vle.packages.test=cmake --build '%1%' --target test
    vle.packages.unzip=unzip
    vle.remote.proxy_ip=
    vle.remote.proxy_port=
    vle.remote.url=http://www.vle-project.org/pub/1.1

### How to modify the preferences.

There are two possibilities for modifying the preferences :
* you can directly edit the vle.conf file, or
* you can use the [vle CLI](VLE-Application-for-vle-1.1) in _configuration_ mode. For example, the command 

<tt>vle -C gvle.editor.font=Monospace 9</tt> will modify the font of the [gvle editor](GVLE-Application-for-vle-1.1).  

In these two cases, the modification can lead to dysfunctions  of vle. 
To reset the preferences, simply remove the vle.conf file and call <tt>vle --restart</tt> from the CLI.

### The gvle preferences

The preferences that starts with <tt>gvle.*</tt> stands for graphical preferences of [gvle](GVLE-Application-for-vle-1.1). The gvle application provides tools to modify them, but you can directly set these preferences.

### The packages preferences

The package preferences (starting with <tt>vle.packages.*</tt>) are essentially preferences for the building process of [packages](VLE-Packages-for-vle-1.1). For example if you want to use parallel buils of 'make' you can call (in this example using 3 threads) :
  
    vle -C  vle.packages.build=cmake --build '%1%'  --target all -- -j3

### The remote preferences

The remote preferences (starting with <tt>vle.remote.*</tt>) are the preferences related to the remote features of vle. You can for example add remote URL pointing to a [package distribution](Package-distribution-for-vle-1.1) with setting the preference :

    vle.remote.url=http://www.vle-project.org/pub/1.1,http://mydistribution/

Be carefull to add only urls that you trust in. Then perfom an update of the local view of the remote packages:

    vle --remote update



