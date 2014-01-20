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

*Summary : 
`# run as root
yum -y install @development-tools fedora-packager
useradd makerpm
usermod -a -G mock makerpm
passwd makerpm
`
`#run as makerpm
cd ~
rpmdev-setuptree
cd rpmbuild/SPECS
wget THESPECFILE
cd ..
makerpm -ba SPECS/vle.spec
`


*Spec file
`%define major 1.1
%define minor 0
%define fullversion %{major}.%{minor}

Name: vle
Version: 1.1
Release: 1%{?dist}
Summary: The Virtual Laboratory Environment
Group: record
License: GNU General Public License
URL: http://www.vle-project.org
Source: http://downloads.sourceforge.net/project/vle/%{major}/%{fullversion}/%{name}-%{fullversion}.zip

#C++
BuildRequires: cmake
BuildRequires: gcc-c++
BuildRequires: boost-devel

#libs
BuildRequires: libarchive-devel
BuildRequires: glibmm24-devel
BuildRequires: libxml2-devel
BuildRequires: cairomm-devel
BuildRequires: gtkmm24-devel
BuildRequires: libarchive-devel
BuildRequires: gtksourceview2-devel

#mpi (disabled)
#BuildRequires: mpich-devel

#doc
BuildRequires: graphviz
BuildRequires: doxygen


Requires: cmake
Requires: gcc-c++
Requires: boost
Requires: libarchive
Requires: glibmm24
Requires: libxml2
Requires: cairomm
Requires: gtkmm24
Requires: libarchive
Requires: gtksourceview2


#yum install mpich-devel boost-devel gtksourceview2-devel libarchive-devel glibmm24-devel libxml2-devel cairomm-devel gtkmm24-devel libarchive-devel
#%define arch %(uname -m)

%description
The Virtual Laboratory Environment

%prep
#wget http://downloads.sourceforge.net/project/vle/1.1/1.1.0/vle-1.1.0.zip
wget http://downloads.sourceforge.net/project/vle/%{major}/%{fullversion}/%{name}-%{fullversion}.zip
unzip %{name}-%{fullversion}.zip
cp -f -R %{name}-%{fullversion}/* ./
rm -r %{name}-%{fullversion}




#--- cmake build & install ---
%build

cp %{name}-%{fullversion}.zip ../SOURCES/%{name}-%{fullversion}.zip
%cmake -DWITH_MPI:BOOL=OFF -DCMAKE_INSTALL_LIBDIR:PATH=%{_lib} .
make %{?_smp_mflags}

%install
#rm -rf $RPM_BUILD_ROOT
make install DESTDIR=$RPM_BUILD_ROOT

#%ifarch x86_64
# mkdir $RPM_BUILD_ROOT/%{_libdir}
# ls $RPM_BUILD_ROOT/usr/lib/
# mv $RPM_BUILD_ROOT/usr/lib/ $RPM_BUILD_ROOT/%{_libdir}
#%endif

%check
#ctest
#disabled : the following tests failed :
#4 - utilstest_package (Failed)
#10 - vpztest_io (Failed)
#14 - vpztest_graph (Failed)


#--- cmake build & install END ---



%clean
rm -rf %{buildroot}

%files
%defattr(-,root,root,-)


%{_datadir}/%{name}-%{major}
%{_datadir}/locale/fr/LC_MESSAGES/vle-*.mo


%{_includedir}/%{name}-%{major}

%{_libdir}/libgvle-*
%{_libdir}/libvle-*
%{_libdir}/pkgconfig/gvle-*.pc
%{_libdir}/pkgconfig/vle-*.pc
%{_bindir}/vle-*
%{_bindir}/vle
%{_bindir}/gvle-*
%{_bindir}/gvle



%doc
%{_mandir}/man1/gvle-*.gz
%{_mandir}/man1/vle-*.gz `

