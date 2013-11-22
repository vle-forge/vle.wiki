The VLE home directory contains bianrioes of packages, configuration file and log files. You should not directly this directory unless you know what you are doing. It has the following hierarchy:

    $VLE_HOME 
       ├─ pkgs-1.1       ; the directory of VLE's packages
       │   └─ vle.output ; an example of package: vle.output.
       │   └─ firemanqss ; another example of package: mypackage.
       │   
       └─ vle.log        ; log of previous execution of VLE
       └─ rvle.log       ; log of previous execution of rvle
       └─ vle.conf       ; the configuration file of VLE

#### The VLE_HOME environment variable

VLE_HOME refers to the location of the VLE home directory. It can be set using the environment variable <tt>VLE_HOME</tt>. If the environment variable is not defined, VLE uses the default path:
* <tt>$HOME/.vle</tt> on Unix/Linux systems (eg. <tt>/home/user/.vle</tt>).
* <tt>$HOME/vle</tt> on Win32 systems which corresponds to the variables: <tt>%HOME%\vle</tt> (eg. <tt>c:\\users\\vle</tt>).

#### The content of pkgs-1.1 environment variable

The packages in </tt>VLE_HOME/pkgs-1.1</tt> are binaries of packages, they are automatically placed into this directory once a source package have been compiled. To compile a package see the [VLE application](VLE-application-for-vle1.1) and more precisely the commands <tt>configure</tt> and <tt>build</tt> in package mode.

#### The configuration file

The [vle.conf](VLE-configuration-file-for-vle-1.1) contains the global settings for VLE. It allows for example to give the number of threads when building a package, or giving remote URL for downloading and installing packages.
