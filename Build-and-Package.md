1. Follow the instructions under [Build from Source](https://github.com/EclairJS/eclairjs-nashorn) in the Nashorn project README to build the Eclair Nashorn Jar.

2. Modify kernel.json under Nashorn project:
 * Go to the dir where you cloned the eclairjs-nashorn project into
 * Edit kernel.json change ```{absolute_path_to_sparkkernel_executable}``` to be ```/Users/{your_name}/local/bin/sparkkernel```
   * Make sure you have the latest version of [Spark Kernel](https://github.com/ibm-et/spark-kernel)
 * Edit kernel.json and change ```ECLAIR_JAR``` to point ```eclair-nashorn-0.1.jar``` location
 * Copy kernel.json to ```~/.ipython/kernels/eclair/kernel.json``` 
   * Gateway 4.0.0 and higher uses ```~/Library/Jupyter/kernels/eclair```

3. Setup and run the Jupyter Gateway:
 ```bash
 git clone https://github.com/jupyter-incubator/kernel_gateway.git
 ```
 Follow instructions at https://github.com/jupyter-incubator/kernel_gateway
 * You only need to follow what is under the **Try It** section
 * Make sure to "sudo pip install" (instead of "pip install")
 <br/><br/>
 ```bash
 jupyter kernelgateway
 ```

4. Run the following: 
 ```bash
 git clone git@github.com:cfa/eclair-node.git
 cd eclair-node
 npm install
 ```

5. To test EclairJS Node is running use: 
 ```bash
 node --harmony examples/rddtop10.js
 ```
   * you should see console output, and in the gateway process also