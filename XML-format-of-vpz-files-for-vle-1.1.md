The VPZ file uses a DTD (Document Type Definition) to define the syntax (http://www.vle-project.org/vle-1.1.0.dtd). In this page we give an example of VPZ file with some explanations. You should not modifyVPZ files unless you know what you are doing. [GVLE]  (GVLE-Application-for-vle-1.1) is the GUI application for editing these files.

Table of content:
* [Example of a VPZ file] (#wiki-vpzexample)
* [XML format for ``vle::value``] (#wiki-vpzvalues)

###<a "vpzexample"/> Example of a VPZ file

    <source lang="xml">
    <xml>
    <?xml version="1.0"?>



Below is the declaration of the use of the vle DTD.

    <!DOCTYPE vle_project PUBLIC "-//VLE TEAM//DTD Strict//EN"
      "http://www.vle-project.org/vle-1.1.0.dtd">
    <vle_project author="..." date="..." version="...">
    <structures>
      <model name="topmodel" type="coupled">
        <in>
          <port name="..." />
          <port name="..." />
        </in>
        <out>
          <port name="..." />
          <port name="..." />
        </out>
        <submodels>
          <model name="a" type="atomic" dynamics="dynamicA"
                 conditions="conditionA" observables="obsA">

Submodels are possibly couple models or atomic models and are used to represent DEVS model hierarchy. 
Thus, the model 'a' is a submodel of 'topmodel' and is an atomic model. In VLE we use the syntax 'topmodel::a' to refer to this dub model.

            <in>
              <port name="..." />
              <port name="..." />
            </in>
            <out>
              <port name="..." />
              <port name="..." />
            </out>
          </model>
          <model name="b" type="atomic">
            <in>
              <port name="..." />
              <port name="..." />
            </in>
            <out>
              <port name="..." />
              <port name="..." />
            </out>
          </model>
        </submodels>
        <connections>
          <connection type="input|output|internal">
            <origin model="..." port="..." />
            <destination model="..." port="..." />
          </connection>
        </connections>
      </model>
    </structures>

Below is the list of dynamics used into the structure defined above. They are C++ plugins and provide the dynamics behavior of atomic models (DEVS functions of atomic model). To write such dynamic, you have to define a C++ classe (ie MyDyn) ``vle::dev::Dynamics`` and add the macro ``DECLARE_DYNAMICS(MyDyn)`` in the end of your cpp file. 

    <dynamics>
      <dynamic name="dynamicA" library="libcounter" package="pkg1"/>

The dynamic declared above refers to the library into ``VLE_HOME/pkgs-1.1/pkg1/plugins/simulator/libcounter.dll`` 

      <dynamic name="dynamicB" library="big" package="pkg2" />
      <dynamic name="dynamicB" library="big" package="pkg3" />
      <dynamic name="dynamicB" library="big" package="pkg3" />
    </dynamics>
    <experiment name="" duration="" begin="" combination="linear">

This is the definition of the experiment which gives initial conditions. These initial conditions possibly cntains multiple values in order to simulate experiment plans.

      <conditions>
        <condition name="conditionA">
          <port name="...">
            <double>34.23</double>
            <double>33.23</double>
            <double>32.23</double>
            <double>31.23</double>
          </port>
        </condition>
      </conditions>
      <views>

There gives the observation system of the model, it allows to produce output files of the simulations. 

        <outputs>
          <output name="outputa" format="local" package="vle.output" 
                  location="" plugin="storage" />

The output plugin declared above refers to the c++ library ``VLE_HOME/pkgs-1.1/vle.output/plugins/output/libfile.so``.

          <output name="outputb" format="local" package="vle.output" 
                  location="" plugin="file" >

Some of the output plugins suche as the 'file' plugin of 'vle.output' can be parameterized, the parameters are given below as ``vle::value::Map``.

            <map><key name="julian-day"><boolean>true</boolean></map>
          </output>
        </outputs>
        <observables>
          <observable name="obsA">
            <port name="x">
              <attachedview name="measureA" />
            </port>
            <port name="y" />
            <port name="z" />
          </observable>
          <observable name="obsB">
            <port name="x" />
            <port name="y">
              <attachedview name="measureA" />
            </port>
            <port name="z" />
          </observable>
        </observables>
        <view name="viewA" type="timed|event|finish" output="outputa" timestep="0.5" />

Three values are possible for the type : "timed|event|finish"
<ol>
<li>timed : observation is called at each timestep.</li>
<li>event : observation is called afetr each DEVS transition (parameter timestep is useless)</li>
<li>finish : observation is called on ly once at the end of simulation (parameter timestep is useless)</li>
</ol>


      </views>
    </experiment>
    </vle_project>
    </xml>
    </source>

###<a name="vpzvalues" /> XML format for ``vle::value``

VLE provides a set of classes for representing data in a polymorphic way. All these classes inherit ``vle::value::Value`` and there are used for DEVS external transitions, observations, experimental conditions and some plug-in. The XML syntax is:

* vle::value::Integer (encapsulate a C++ long integer) :

         <integer>10</integer>
    
* vle::value::Double (encapsulate a C++ double):

        <double>20.003</double>

* vle::value::Boolean (encapsulate a C++ bool):

        <boolean>true</boolean>
        <boolean>1</boolean>

* vle::value::String (encapsulate a C++ ``std::string``):

        <string>this is a string.</string>

* vle::value::Table: a 2 dimension array of real (encapsulate a C++ ``boost::multi_array<2,double>``):

        <table width="4" height="2"> 0 1 2 3 4 5 6 7 </table>

* vle::value::Tuple: a 1 dimension array of real (encapsulate a C++ ``std::vector<double>``):

        <tuple> 1 2 3 4 5 6 7 8 9 10 11 12 </tuple>

* vle::value::Value: a 1 dimmension array of values (encapsulates a ``std::vector<Value*>``):

        <set>
          <string>totot</string>
          <integer>123</integer>
        </set>

* vle::value::Map: a dictionary (encapsulates a ``std::map<std::string,Value*>``):

        <map>
          <key name="tutu"><integer>123</integer></key>
          <key name="tata"><double>123.654987</double></key>
        </map>

* vle::value::Matix: a 2 dim. array of values (encapsulate ``boost::multi_array<2,Value*>``):

        <matrix rows="" columns="" rowmax="" columnmax=""
                rowstep="" columnstep="">
           <!-- rows * columns values -->
        </matrix>``

* vle::value::Xml: a Xml code (encapsulates a C++ ``std::string``):

        <xml>
          <![CDATA[
            [...] ### free data
          ]]>
        </xml>
