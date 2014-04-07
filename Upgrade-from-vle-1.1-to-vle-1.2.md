
First of all you should save your package before trying to update it. The modifications to perform on your package proposed here rely on the fact that you did not modified the mentionned files. 

3) Update the vpz files into  ``mypkg/exp/``

a) using a text editor, remove the xml tag for duration and begin, e.g : replace  : 

      <experiment name="ExtUpLV" duration="0.500000000000000" begin="0.000000000000000" combination="linear"  >

with

      <experiment name="ExtUpLV"  combination="linear"  >

b) add the specific condition called "simulation_engine" with begin and duration tags ; e.g 

      <conditions>
        <condition name="simulation_engine" >
          <port name="begin">
            <double>0.0</double>
          </port>  
          <port name="duration">
            <double>0.5</double>
          </port> 
      </condition>