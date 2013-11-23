The <tt>vle</tt> application is the CLI (command line interface) of the VLE project.
To acces to this application :
* On Linux/Unix, simply type the command ``vle --help`` in a terminal. The CLI vle has to be into the <tt>PATH</tt>.
* On Windows, open a command interpreter (application 'cmd') and type the absolute path to the vle lbinary location e.g. : ``c:\vle-1.1\bin\vle --help``. By default vle is not set into the path, otherwise the command ``vle --help`` should work


### The help message 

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
  



The key, in command line interface:

 vle -P name_of_the_directory [command] files ....

Commands are:
* ''<tt>create</tt>'' to build a new package in the <tt>VLE_HOME/pkgs</tt>
* ''<tt>configure</tt>'' try to run the CMake program in your package.
* ''<tt>build</tt>'' try to compile your package.
* ''<tt>test</tt>'' try the unit test of your package if they exist.
* ''<tt>packages</tt>'' try to build source and binary Zip of your package.
* ''<tt>depends</tt>'' show the depends of your packages.
* ''<tt>list</tt>'' lists all Vpz and plugins of your packages.

* vle -P firemanqss configure
** execute in the build directory, the cmake command.
** this command is equivalent to:
 cd $VLE_HOME/pkgs/firemanqss
 mkdir build
 cmake -DCMAKE_INSTALL_PREFIX=$VLE_HOME/pkgs/firemanqss -DCMAKE_BUILD_TYPE=RelWithDebInfo ..

* vle -P firemanqss build
** execute in the build directory, the make command.
** execute in the src, the make install command.
** this command is equivalent to:
 cd $VLE_HOME/pkgs/firemanqss/build
 make all
 cd $VLE_HOME/pkgs/firemanqss/build/src
 make install

* vle -P firemanqss list
** this command is equivalent to:
 ls -1 $VLE_HOME/pkgs/firemanqss/lib/*.so
 ls -1 $VLE_HOME/pkgs/firemanqss/exp/*.vpz

* vle --package firemanqss package
** build a source and binary zip file into the build directory.
** this command is equivalent to:
 cd $VLE_HOME/pkgs/firemanqss/build
 make package package_source

* vle -P firemanqss firemanqss.vpz
** Execute the simulation
 vle --package firemanqss firemanqss.vpz
 vle --package firemanqss firemanqss.vpz firemanqss2.vpz
** Execute the manager into 4 threads
 vle -m -o 4 --package firemanqss firemanqss.vpz

### Création de paquets sources et binaires

* La création des paquets ''sources'' et ''binaires'' est à la charge du programme [http://www.cmake.org CPack]. Le but de ces paquets est double :
** Fournir un moyen simple de s'échanger des modèles ;
** Préparer la plate-forme VLE à disposer d'un dépôt de modèles.
