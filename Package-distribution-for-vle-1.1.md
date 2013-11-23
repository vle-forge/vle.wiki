VLE offers the possibility to define its own distribution of packages. 
This is a new feature and is still considered as experimental. A distribution is an URL where are stored packages and a description file <tt>packages.pkg</tt>. 
For an example, you can look at the [VLE distribution](VLE-Package-distribution-for-vle-1.1).
The content of a distribution should have the following structure.

    $http://mydistribution/
      └─ packages.pkg          ; the package description file
      └─ mypkg1.tar.bz2        ; the first package of the distribution
      └─ mypkg2.tar.bz2        ; the 2nd package of the distribution
      └─ ...

The <tt>packages.pkg</tt> is simply the concatenation of the <tt>Description.txt</tt> files of the packages contained into the distribution (see [VLE packages page](VLE Packages for vle 1.1)). For example:


     Package: mypkg1
     Version: 0.1.0
     Depends: 
     Build-Depends: 
     Conflicts: 
     Maintainer: Gauthier Quesnel <quesnel@users.sourceforge.net>
     Description: An extension to build difference equation models
      .
     Tags: extension
     Url: http://www.vle-project.org/pub/1.1
     Size: 0
     MD5sum: xxxx 
     Package: mypkg2
     Version: 0.1.0
     Depends: 
     Build-Depends: 
     Conflicts: 
     Maintainer: Gauthier Quesnel <quesnel@users.sourceforge.net>
     Description: An extension to build FSA models
      .
     Tags: extension
     Url: http://www.vle-project.org/pub/1.1
     Size: 0
     MD5sum: xxxx
    

The <tt>tar.bz2</tt> files are compressed archives of the source code of packages. For the moment only source code is provided into distribution. During install, the compilation process is called. See the remote cmode of the [vle CLI] (VLE-Application-for-vle-1.1).

If you want that others use your distribution, you have to tell them to add a remote URL into their vle.conf file (see the remote preferences of [vle.conf documentaion](VLE-configuration-file-for-vle-1.1)).

