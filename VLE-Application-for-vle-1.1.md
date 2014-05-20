The <tt>vle</tt> application is the CLI (command line interface) of the VLE project.

Table of content:

* [How to use CLI application](#wiki-UseCLI)
* [The help message](#wiki-HelpMessage)
* [The _package_ mode ](#wiki-PackageMode)
* [The _remote_ mode ](#wiki-RemoteMode)
* [The _config_ mode ](#wiki-ConfigMode)

###<a name="UseCLI" /> How to use CLI application

To get access to this application :
* On Linux/Unix, simply type the command ``vle --help`` in a terminal. The CLI vle has to be into the <tt>PATH</tt>.
* On Windows, open a command interpreter (application 'cmd') and type the absolute path to the vle binary location e.g. : ``c:\vle-1.1\bin\vle --help``. By default vle is not set into the path, otherwise the command ``vle --help`` should work.


###<a name="HelpMessage" /> The help message 

The command ``vle --help`` should produce the following message.

    -h [ --help ]               Produce help message
    -v [ --version ]            Print version string
    --infos                     Informations of VLE
    --restart                   Remove configuration file of VLE
    --list                      Show the list of installed package
    --log-file                  Trace of simulation(s) are reported to the
                                standard file ($VLE_HOME/vle.log
    --log-stdout                Trace of the simulation(s) are reported to the
                                standard output
    -m [ --manager ]            Use the manager mode to run experimental frames
    -o [ --processor ] arg (=1) Select number of processor in manager mode [>= 0]
    -V [ --verbose ] arg (=0)   Verbose mode 0 - 3. [default 0]
                                0 no trace and no long exception
                                1 small simulation trace and long exception
                                2 long simulation trace
                                3 all simulation trace
    -P [ --package ] arg        Select package mode,
                                  package name [options]...
                                vle -P foo create: build new foo package
                                vle -P foo configure: configure the foo package
                                vle -P foo build: build the foo package
                                vle -P foo test: start a unit test campaign
                                vle -P foo install: install libs
                                vle -P foo clean: clean up the build directory
                                vle -P foo rclean: delete binary directories
                                vle -P foo package: build packages
                                vle -P foo all: build all depends of foo package
                                vle -P foo depends: list depends of foo package
                                vle -P foo list: list vpz and library package
    -R [ --remote ] arg         Select remote mode,
                                  remote [command] [packages]...
                                vle -R update: update the database
                                vle -R search expression: search in database
                                vle -R local_search expression: search in local
                                vle -R install package: install package
                                vle -R source package: download source package
                                vle -R show package: show package in database
                                vle -R localshow package: show package in local
    -C [ --config ] arg         Select configuration mode,
                                  config variable value
                                Update the vle.conf configuration file. Assign
                                `value' to the `variable'
                                vle -C vle.author me
                                vle -C gvle.editor.font Monospace 10
  
###<a name="PackageMode" /> The _package_ mode 

The _package_ mode of vle application `vle -P mypackage` is used to manipulate packages. A typical use case of these commands is :

First you can generate a template package in the current directory with `vle -P mypackage create`. Note that you can use any name for your package, if it is not already used. To see the package names that are already used, use the command <tt>vle --list</tt>. The directory created has the structure detailed into [this page](VLE-Packages-for-vle-1.1). Then you could configure and build the package `vle -P mypackage configure build`. The configure command actually calls <tt>cmake</tt> in order to initiate the compilation process. A directory <tt>mypackage/buildvle</tt> is then created. The build command will call <tt>make all</tt> and <tt>make install</tt>. The binaries are installed into the [VLE_HOME](VLE-Home-for-vle-1.1) : more precisely into <tt>VLE_HOME/pkgs-1.1/mypackage</tt>. Note that you can customize how vle calls <tt>cmake</tt> and <tt>make</tt> via the commands configure and build by editing the [vle.conf file](VLE-configuration-file-for-vle-1.1). 

Then you can start modeling (creating/modifying VPZ and cpp files) by using the [gvle application](GVLE-Application-for-vle-1.1). Before simulation, you have to call compiling processes (commands configure and build). 

You can now simulate your models calling `vle -P mypackage mymodel.vpz`. It will call the simulation of the model  <tt>VLE_HOME/pkgs-1.1/mypackage/exp/mymodel.vpz</tt>. The output files (if there are some) are produced into the current directory. If your model contains an experiment plan (many combinations of inputs) and you want to perform simulation in parallel, you can use the commands <tt>--manager</tt> and <tt>--processor</tt>. The first one declares that you will simulate all the input combinations, the second is used to give the number of threads to use for parallel simulations. Eg.: <tt>vle -P --manager --processor=5 -P myackage mymodel.vpz</tt>

If you want to remove the binaries of your application you can use `vle -P mypackage clean` or `vle -P mypackage rclean`. The first one will remove the directory <tt>mypackage/buildvle</tt>. The second one will remove the directory <tt>VLE_HOME/pkgs-1.1/mypackage</tt>. If you prefer, you can instead use your file explorer directly  in order to remove those directories.

If you want to produce a compressed archive of your package in order to share it with others, you can call the command `vle -P mypackage package`.

###<a name="RemodeMode" /> The _remote_ mode 

The _remote_ mode of vle application `vle --remote` is used to download or install packages that are available in [distributions](Package-distribution-for-vle-1.1). It is an experimental feature available since vle-1.1. One can declare new remote distributions by adding remote URL into the [vle.conf file](VLE-configuration-file-for-vle-1.1). Be very carefull to add only URLs you trust in. By default, there is the [VLE distribution](VLE-Package-distribution-for-vle-1.1). A typical use case of these commands is :

First you can update the state of your local packages with `vle -R update`. This command modifies the <tt>pkgs-1.1/local.pkg</tt> and <tt>pkgs-1.1/remote.pkg</tt> located into the [VLE_HOME](VLE-Home-for-vle-1.1). The first one lists the packages installed on your computer, the second lists the packages available for installation. They have the same format as the <tt>packages.pkg</tt> file of [distribution](Package-distribution-for-vle-1.1). the update command will also gives the packages for which there are ew updates on the remote distributions.

Then ou can search for a particular remote package to install. For example, to search for the package <tt>vle.output</tt> distributed by the [VLE distribution](VLE-Package-distribution-for-vle-1.1), you can use the command (eg. on windows):   

     C:\>c:\vle-1.1\bin\vle -R search vle.output
     Found remote packages:
     vle.output       from http://www.vle-project.org/pub/1.1
The command gives the packages that have been found and the URL where they are stored.

Finally you can install the package with the command `vle -R install vle.output` this will download into a temporary directory the package source and launch the compilation processes described into the _package_ mode. 

###<a name="ConfigMode" /> The _configuration_ mode 

The _configuration_ mode  <tt>vle -C</tt> is a feature that allows you to update values of the [vle.conf file](VLE-configuration-file-for-vle-1.1). It is provided so that users do not edit the vle.conf file directly.