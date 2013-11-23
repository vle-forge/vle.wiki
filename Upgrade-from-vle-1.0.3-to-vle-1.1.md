This page contains informations for model developpers who are interested in using vle 1.1 for packages developped with vle 1.0.3. First of all, you have to remove the vle configuration file

    rm  $VLE_HOME/vle.conf

Then, the modifications to perform on a package called mypackage are the following:

    In the directory mypackage/cmake/ : copy the scripts VleCheckPackageConfig.cmake (TODO, give the file) 

    Into the file mypackage/CMakeLists.txt, look for the dependencies (in this example, there is only one dependency to the package vle.extension.difference-equation) : 

    1. First, check for expected dependencies 

   ##
   ## Check libraries with pkgconfig
   ##
   FIND_PACKAGE(PkgConfig REQUIRED)
   PKG_CHECK_MODULES(VLE vle-1.1 REQUIRED)
   ##
   ## Check VLE's packages
   ##
   FIND_PACKAGE(VleCheckPackage REQUIRED)
   SET(VLE_ABI_VERSION 1.1)
   VLE_CHECK_PACKAGE(DIFFERENCE_EQU vle.extension.difference-equation)
   if (NOT DIFFERENCE_EQU_FOUND)
      message(SEND_ERROR "Missing vle.extension.difference-equation")
   endif (NOT DIFFERENCE_EQU_FOUND)

    2. Then, for each DEVS extension used, declare functions for symplifying compilation of simulation plugins (here, we give an example with the extension vle.extension.difference-equation) 

  ##
  ## Define function to simplify the definition of simulations plugins.
  ##
  FUNCTION(DeclareDifferenceEquationDynamics name sources)
    ADD_LIBRARY(${name} MODULE ${sources})
    TARGET_LINK_LIBRARIES(${name} ${VLE_LIBRARIES} ${DIFFERENCE_EQU_LIBRARIES})
    INSTALL(TARGETS ${name}
    RUNTIME DESTINATION plugins/simulator
    LIBRARY DESTINATION plugins/simulator)
  ENDFUNCTION(DeclareDifferenceEquationDynamics name sources)

    Into the file, mypackage/src/CMakeLists.txt, update compilation procedures with high level CMake functions given above. 

    1. First: declare include and link directories using the dependencies, for example, with a depency on vle.extension.difference-equation: 

   include_directories(${CMAKE_SOURCE_DIR}/src ${VLE_INCLUDE_DIRS}
                 ${Boost_INCLUDE_DIRS} ${DIFFERENCE_EQU_INCLUDE_DIRS})
   link_directories(${VLE_LIBRARY_DIRS} ${Boost_LIBRARY_DIRS} ${DIFFERENCE_EQU_LIBRARY_DIRS})

    2. Then: for each Dynamic into "mypackage", use the high level functions for compiling the corresponding extension : 

  DeclareDifferenceEquationDynamics(myDifferenceEquationDynamic "myDifferenceEquationDynamic.cpp")

    Into the cpp files, mypackage/src/mydynamic.cpp, 

    1. remove DECLARE_NAMED_DYNAMICS, replace with DECLARE_DYNAMICS : only one dynamic can be defined into one library. 
    2. If the dynamic uses a random number generator utils::Rand, the utils::Rand has to be a class member of the dynamic because PRNG is not provided at the level of the simulation. (WARNING should be replaced with something else soon). 
    3. replace vle::devs::Time::infinity with vle::devs::infinity 
    4. many includes haves changed : no more global include for value, utils, devs ... For example :

        - replace #include <vle/value.hpp> with #include <vle/value/Matrix.hpp> if you intend to use matrices. 
        - replace #include<vle/utils.hpp> with #include <vle/utils/DateTime.hpp> iy you need to convert dates 

    The modification can be required also for some extensions :

        - replace #include <vle/extension/DifferenceEquation.hpp> 
        with #include <vle/extension/difference-equation/Multiple.hpp> 

    5. replace the call to output.addEvent(evt) by output.push_back(evt) (mainly in Decision extension) 

    Into the vpz files, mypackage/exp/mymodel.vpz, 

    1. remove the xml tag replica. (WARNING should be replaced with something else soon). 
    2. update the output tag to point output plugins to vle.output ; e.g :

        replace plugin="file" with package="vle.output" plugin="file" 

    3. update the dynamics : set the name of the package and the library. The tag "Model" is no more used because there is only one dynamic by library 