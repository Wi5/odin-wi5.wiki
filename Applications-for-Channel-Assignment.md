There are three applications for channel assignment:

- [ChannelPrompt](https://github.com/Wi5/odin-wi5-controller/blob/master/src/main/java/net/floodlightcontroller/odin/applications/ChannelPrompt.java). Interactive (prompt-based) application, which allows the user to introduce a channel number for each AP throught the keyboard.

- [ChannelLoop](https://github.com/Wi5/odin-wi5-controller/blob/master/src/main/java/net/floodlightcontroller/odin/applications/ChannelLoop.java). It performs a continuous loop (10 sec) between the 11 channels of 2.4 GHz. The application moves an AP between all the channels.

- [ChannelAssignment](https://github.com/Wi5/odin-wi5-controller/blob/master/src/main/java/net/floodlightcontroller/odin/applications/ChannelAssignment.java). Algorithm for optimal channel assignment. It takes monitoring info as an input, runs an algorithm and implements the resulting channel assigmnent in the APs, moving the AP itself and its associated STAs.


These are the parameters that the user can set for the application, using [poolfile](https://github.com/Wi5/odin-wi5-controller/blob/master/poolfile):

- `TimeToStart`(sec): The application will wait some seconds before starting. It gives time to the user to start the agents.
- `Period`(sec): The optimisation algorithm is run every period.
- `ScanningInterval`(sec): Time used for collecting the monitoring information. 
- `AddedTime`(sec)
- `Channel`: Initial channel 
- `Method`: Three values can be chosen: 
  - `1`: Wi-5 algorithm. It will use the algorithm for optimal channel selection.
  - `2`: Random channel selection.
  - `3`: Least Congested Channel (LCC).



For this one, you need some additional configurations in the controller:

1. Download and Install MATLAB Compiler Runtime (MCR) libraries R2015a (v8.5) from https://www.mathworks.com/products/compiler/mcr.html

This document assumes that the MCR is installed to location `$MCR`. You can set an environment variable named `$MCR` for your system, or replace `$MCR` with the exact path to the installation in the following steps.
   
2. Commands after download and unzip MCR:

```   
   chmod +x -R MCR/
   ./install -mode silent -agreeToLicense yes
````

3. Copy the following `jar` into your project, and add it to the build path.
```
    $MCR/MATLAB_Runtime/v85/toolbox/javabuilder/jar/javabuilder.jar
```
 
4. Copy `wi5.jar` in this zip archieve into the project and add it to the build path.

5. The following direcotires should be added to the `LD_LIBRARY_PATH`. 

```  
$MCR/MATLAB_Runtime/v85/runtime/glnxa64:$MCR/MATLAB_Runtime/v85/bin/glnxa64:$MCR/MATLAB_Runtime/v85/sys/os/glnxa64:$MCR/MATLAB_Runtime/v85/sys/opengl/lib/glnxa64
```  

*IMPORTANT*: We have observed system errors when `LD_LIBRARY_PATH` is modified permanently (by modifying `/etc/ld.so.conf.d/` or by other means). 

Therefore, we modify it within the terminal that is to run the odin controller with the following command:

```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MCR/MATLAB_Runtime/v85/runtime/glnxa64:$MCR/MATLAB_Runtime/v85/bin/glnxa64:$MCR/MATLAB_Runtime/v85/sys/os/glnxa64:$MCR/MATLAB_Runtime/v85/sys/opengl/lib/glnxa64
```

It is adequate to run this command once, just before odin controller is started. 
    
For example, with MCR installed in `/usr/local/MATLAB`, you have to execute the following command:
   
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/MATLAB/MATLAB_Runtime/v85/runtime/glnxa64:/usr/local/MATLAB/MATLAB_Runtime/v85/bin/glnxa64:/usr/local/MATLAB/MATLAB_Runtime/v85/sys/os/glnxa64:/usr/local/MATLAB/MATLAB_Runtime/v85/sys/opengl/lib/glnxa64
```
