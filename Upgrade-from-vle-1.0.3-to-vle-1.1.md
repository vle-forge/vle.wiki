### Install vle 1.1
TODO

### Upgrade your package developped under vle-1.0.3

First of all you should save your package before trying to update it. The modifications to perform on your package proposed here rely on the fact that you did not modified the mentionned files. While updating these files, you should also take into account the modifications you performed.

1) Update the cmake scripts. 

a) In the directory ``mypkg/cmake``, remove all files and add all files are here : https://github.com/vle-forge/vle/tree/master/share/template/package/cmake. 

b) Replace the file ``mypkg/CMakeLists.txt`` by this one https://github.com/vle-forge/vle/blob/master/share/template/package/CMakeLists.txt. Update the project name : replace ``MyProject`` into the line ``PROJECT(MyProject)``  by your package name. Uncomment all extensions you need for your package, eg. remove the symbol # in front of 

       #VLE_CHECK_PACKAGE(DIFFERENCE_EQU vle.extension.difference-equation)  
       ..... 
       #if (NOT DIFFERENCE_EQU_FOUND)
           #message(SEND_ERROR "Missing vle.extension.difference-equation")
       #endif (NOT DIFFERENCE_EQU_FOUND)


c) Replace the file ``mypkg/src/CMakeLists.txt`` with the file here https://github.com/vle-forge/vle/blob/master/share/template/package/src/CMakeLists.txt. Into this file declare the dynamics you compile for example replace the line ``DeclareDevsDynamics(Simple "Simple.cpp")`` by :

       DeclareDifferenceEquationDynamics(Mymodel "Mymodel.cpp")
       DeclareFsaDynamics(MymodelFsa "MymodelFsa.cpp")




 
 

 