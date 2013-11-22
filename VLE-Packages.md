Packages in VLE are autonomous project which regroup source code of DEVS models, VPZ files, documentations and datas. The goal of the packages in VLE are to propose an easily aspect to develop big models and share models between modeler. Package are introduced in VLE 0.8.

### Home of VLE

The home directory of VLE is defined by the environment variable <tt>VLE_HOME</tt>. If the environment variable is not defined, VLE use the default path:
* <tt>$HOME/.vle</tt> on Unix/Linux systems (eg. <tt>/home/user/.vle</tt>).
* <tt>$HOME/vle</tt> on Win32 systems which corresponds to the variables: <tt>%HOMEDRIVE%%HOMEPATH%\vle</tt> (eg. <tt>c:\\documents and settings\\user\\vle</tt>).

The home directory of VLE have the following hierarchy:
``
    $VLE_HOME <br /> 
       ├─ pkgs           ; the directory of VLE's packages<br /> 
       │   └─ firemanqss ; an example of paquet: firemanqss.<br /> 
       │       ├─ build  ; One directory per package.<br /> 
       │       ├─ data<br /> 
       │       ├─ doc<br /> 
       │       ├─ exp<br /> 
       │       ├─ lib<br /> 
       │       └─ src<br /> 
       └─ vle.log        ; log of previous execution of VLE<br /> 
``
If you wan to use packages with VLE, GVLE etc. you need to copy or link the directory into the <tt>$VLE_HOME/pkgs</tt> directory. For example, on Linux/Unix systems:

<source lang=bash>
# We have the source of the package in the </tt>$HOME/git</tt> directory:
cd $HOME/git
git clone git://www.vle-project.org/git/firemanqss.git

# We link the directory of the package into the $VLE_HOME/pkgs directory:
cd $VLE_HOME/pkgs
ln -s $HOME/git/firemanqss
</source>

### Hierarchy of the package

A package or project in VLE have several directory and sub-directory. Each file and directory are important. The following description is a default package in provide in VLE:

 $VLE_HOME/pkgs/firemanqss
  ├─ build          ; the compilation directory (temporary directory)
  ├─ cmake          ; cmake scripts
  ├─ data           ; data of your package
  ├─ doc            ; documentation of your package
  ├─ exp            ; experience, ie. vpz, of your package
  ├─ lib            ; shared library directory (shared between packages) (temporary directory)
  ├─ plugins        ; simulators, modeling plugins
  ├─ src            ; models' sources of your package
  ├─ Authors.txt    ; authors of your package
  ├─ License.txt    ; license of your package
  ├─ News.txt       ; news about evolution of your package
  ├─ Readme.txt     ; some notes about your package
  └─ CMakeList.txt  ; a CMake script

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

