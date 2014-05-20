VLE offers the possibility to define its own distribution of packages. 
This is a new feature and is still considered as experimental. A distribution is a set of [VLE packages](VLE Packages for vle 1.1) provided on an URL and a description file <tt>packages.pkg</tt>. 
For an example, you can look at the [VLE distribution](VLE-Package-distribution-for-vle-1.1).

Table of content:

* [How to use a distribution](#wiki-UseADistribution)
* [Content of a distribution](#wiki-contentOfDistribution)

###<a name="UseADistribution" /> How to use a distribution

To use a package distribution you have to add a remote URL into your vle.conf file (see the remote preferences of [vle.conf documentation](VLE-configuration-file-for-vle-1.1)). Be carefull to add only URLs that you trust in. For example to add an URL of a distribution <tt>http://mydistribution/</tt>, update the following line

    vle.remote.url=http://www.vle-project.org/pub/1.1

with

    vle.remote.url=http://www.vle-project.org/pub/1.1,http://mydistribution/

Then perfom an update of the local view of the remote packages:

    vle --remote update

To install packages from this distribution you can use the remote mode the [vle CLI] (VLE-Application-for-vle-1.1).

###<a name="contentOfDistribution" /> Content of a distribution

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
    

The <tt>tar.bz2</tt> files are compressed archives of the source code of packages. For the moment only source code is provided into distribution.



