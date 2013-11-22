The home directory of VLE is defined by the environment variable <tt>VLE_HOME</tt>. If the environment variable is not defined, VLE use the default path:
* <tt>$HOME/.vle</tt> on Unix/Linux systems (eg. <tt>/home/user/.vle</tt>).
* <tt>$HOME/vle</tt> on Win32 systems which corresponds to the variables: <tt>%HOMEDRIVE%%HOMEPATH%\vle</tt> (eg. <tt>c:\\documents and settings\\user\\vle</tt>).

The home directory of VLE have the following hierarchy:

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