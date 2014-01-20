This wiki is intented to give technical details for the [vle-project](http://www.vle-project.org/wiki/Main_Page).
It provides documentation for the following vle versions :
* [vle-1.1.0](wiki/Home-for-vle-1.1)
* [vle-1.0.3](wiki/Home-for-vle-1.0)
* [vle-dev](wiki/Home-for-vle-dev)

### How to upgrade
Details are given to users in order to upgrade form one version to another:
* [Upgrade from vle-1.0.3 to vle-1.1](wiki/Upgrade-from-vle-1.0.3-to-vle-1.1)

### Change log

TODO

### Todo list

See the [Roadmap](wiki/roadmap)

### Bug reports

See the page [write patchs](wiki/patchs)

# Build a RPM
## Known bugs.
* Do not use cpack. Cpack do not computes proper dependencies and wrongly register system directories as owned by the RPM. Instead, use the standard way, by writing a spec file. The documentation for writing such files is [here](https://fedoraproject.org/wiki/How_to_create_an_RPM_package)
* Due to a bug in cmake scripts, MPI is not detected properly. The actual RPM disable MPI support as a workaround.

## Build a RPM for your platform
* First set your system by following the section : [Preparing your system](https://fedoraproject.org/wiki/How_to_create_an_RPM_package#Preparing_your_system).
* Login as the makerpm user, download the spec file, and store it in /home/makerpm/
* Compute the RPM by running rpmbuild -ba SPECS/vle.spec
* If rpmbuild complains of missing dependancies, install them with yum install missing_stuff
* There is a dirty patch in the spec file to make x86_64 compatible RPM. the problem is that cmake (or make???) always install libs to $DESTDIR/usr/lib. x86_64 libs must go to $DESTDIR/usr/lib64. There must be a way to provide to make or cmake a proper path to the destination lib folder


*Summary : 
`# run as root`

`yum -y install @development-tools fedora-packager`

`useradd makerpm`

`usermod -a -G mock makerpm`

`passwd makerpm`


`#run as makerpm`

`cd ~`

`rpmdev-setuptree`

`cd rpmbuild/SPECS`

`wget THESPECFILE`

`cd ..`

`makerpm -ba SPECS/vle.spec`


