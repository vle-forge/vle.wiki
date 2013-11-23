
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
