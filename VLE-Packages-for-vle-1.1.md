Packages in VLE are autonomous projects which gather for example source code of DEVS models, VPZ files, documentations or datas. The goal of the packages in VLE are to improve the development of big models and to facilitate the sharing of models and code.

### Example of a package hierarchy

    $mypackage
       |─ Authors.txt           ; a Authors file  
       |─ CMakeCPack.cmake      ; CMake packaging script
       |─ CMakeLists.txt        ; a root CMakeFile
       |─ Description.txt       ; a Description file 
       |─ License.txt           ; a Licence file 
       |─ News.txt              ; a News file 
       |─ Readme.txt            ; a Readme file
       |─ buildvle/             ; the compilation directory, it should not be directly modified
       |─ cmake/                ; cmake scripts
       |─ data/                 ; data of your package
       |─ doc/                  ; documentation of your package
       |─ exp/                  ; experience, ie. vpz, of your package
       │   └─ CMakeLists.txt    ; CMake file of the directory exp
       │   └─ mymodel.vpz       ; your experiment (vpz file)
       | src/                   ; directory of the source code
       │   └─ CMakeLists.txt    ; CMake file of the directory src
       │   └─ mydynamics.cpp    ; cpp code for your dynamics (DEVS atomic model)
       | test/                  ; directory containing the unit tests for your package
      

A package or project in VLE have several directory and sub-directory. Although all files have their importance we will detail only the most important. 

### The VPZ files into the exp directory (eg. mymodel.cpp)

A VPZ file represents a model and the experiment associated to the model. It can be simulated by [vle application](VLE-Application-for-vle1.1). You can edit the model with the [gvle application](GVLE-Application-for-vle1.1).

### The cpp into src directory (eg. mydynamics.cpp)

If you have the most integrated mode of use of VLE (using modeling plugins into [gvle](GVLE-Application-for-vle1.1)), it is not required that you modify these files. 

Each <tt>cpp</tt> files into <tt>src/</tt> and represents an atomic model. An atomic model is a cpp class that inherits from <tt>vle::devs::Dynacmis</tt>. Moreover a macro such as <tt>DECLARE_DYNAMICS</tt>

### The CMakeLists.txt files 

Once again, if you have the most integrated mode of use of VLE it is not required that you modify these files. 

These file are present in each subdirectory of a package. Depending on their location they have different roles.
For examples the <tt>CMakeLists.txt</tt> file at the root directory declares the project and search for VLE includes and binaries. The <tt>CMakeLists.txt</tt> in <tt>src/</tt> declares the cpp target to compile and to install.  


### Howto use VLE with packages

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

### Notes API

* We provide, in the <tt>vle::devs::Dynamics</tt> class, a set of functions to access files in the current package or in external package.
<source lang=cpp>
std::string getPackageDir() const;
std::string getPackageLibDir() const;
std::string getPackageSrcDir() const;
std::string getPackageDataDir() const;
std::string getPackageDocDir() const;
std::string getPackageExpDir() const;
std::string getPackageBuildDir() const;
std::string getPackageFile(const std::string& name) const;
std::string getPackageLibFile(const std::string& name) const;
std::string getPackageSrcFile(const std::string& name) const;
std::string getPackageDataFile(const std::string& name) const;
std::string getPackageDocFile(const std::string& name) const;
std::string getPackageExpFile(const std::string& name) const;

std::string getExternalPackageDir() const;
std::string getExternalPackageLibDir() const;
std::string getExternalPackageSrcDir() const;
std::string getExternalPackageDataDir() const;
std::string getExternalPackageDocDir() const;
std::string getExternalPackageExpDir() const;
std::string getExternalPackageBuildDir() const;
std::string getExternalPackageFile(const std::string& name) const;
std::string getExternalPackageLibFile(const std::string& name) const;
std::string getExternalPackageSrcFile(const std::string& name) const;
std::string getExternalPackageDataFile(const std::string& name) const;
std::string getExternalPackageDocFile(const std::string& name) const;
std::string getExternalPackageExpFile(const std::string& name) const;
</source>
* Example:
<source lang="cpp">
// To get the complete path of the current package
getPackageDataDir(); // returns "$VLE_HOME/pkgs/<name>/data"

// To get a file in the data directory of the current package:
getPackageDataFile("file.dat"); // returns "$VLE_HOME/pkgs/<name>/data/file.dat"
</source>

{{Languages}}

### TODO VLE 1.1 package update

Since VLE 1.0, packages can now provide shared libraries and plug-ins instead of only plug-ins. Shared libraries must be installed into the 'lib' directory of packages, plug-ins are installed into the 'plugins/simulators' directory.

If you have already developed a package you need to :

1. Update the install directory of your simulators. For example, in your src/CMakeLists.txt file, you need to change the line:
<source lang="cmake">
INSTALL(xxx MODULE lib RUNTIME lib ARCHIVE lib)
</source>
With:
<source lang="cmake">
INSTALL(xxx MODULE plugins/simulator RUNTIME plugins/simulator ARCHIVE
plugins/simulator)
</source>

2. Update all your dynamics element in VPZ. With VLE 1.0 the attribute model is not use, you need to remove it and build on plug-ins per class.

To establish a link with an another package, you need to apply several modifications of yours packages.

* add a 'cmake' directory and copy the [http://www.vle-project.org/pub/VleCheckPackageConfig.cmake latest version] of the [[VleCheckPackage.cmake]] scripts
* add the following line into the root CMakeLists.txt:
<source lang="cmake">
FindPackage(VleCheckPackage REQUIRED)
</source>
* add the detection of the package you want (always in the root CMakelist.txt):
<source lang="cmake">
VleCheckPackage(Xxx package)
</source>
The script will assign:
* <tt>Xxx_FOUND</tt> to '1' of the package is founded in <tt>VLE_HOME</tt>.
* <tt>Xxx_INCLUDE_DIRS</tt> to <tt>VLE_HOME/pkgs/package/src</tt>
* <tt>Xxx_LIBRARIES</tt> to the list of file founded into the  <tt>VLE_HOME/pkgs/package/lib/</tt> directory.

