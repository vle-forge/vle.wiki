The VLE home directory has the following hierarchy:

    $VLE_HOME 
       ├─ pkgs           ; the directory of VLE's packages
       │   └─ firemanqss ; an example of paquet: firemanqss.
       │       ├─ build  ; One directory per package.
       │       ├─ data
       │       ├─ doc
       │       ├─ exp
       │       ├─ lib
       │       └─ src
       └─ vle.log        ; log of previous execution of VLE

VLE_HOME refers to the location of the VLE home directory. It can be set using the environment variable <tt>VLE_HOME</tt>. If the environment variable is not defined, VLE uses the default path:
* <tt>$HOME/.vle</tt> on Unix/Linux systems (eg. <tt>/home/user/.vle</tt>).
* <tt>$HOME/vle</tt> on Win32 systems which corresponds to the variables: <tt>%HOME%\vle</tt> (eg. <tt>c:\\users\\vle</tt>).

