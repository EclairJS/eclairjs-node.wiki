1. Follow the instructions under [Build from Source](https://github.com/EclairJS/eclairjs-nashorn/README.md) in the Nashorn project README to build the Eclair Nashorn Jar.

2. Modify kernel.json and copy to appropriate location by following the section on [Setting Up Kernel Configuration for EclairJS](https://github.com/EclairJS/eclairjs-nashorn/wikis/Running-EclairJS-Nashorn-With-Jupyter-Notebooks#kernel_json) _Q: DOES THIS NEED TO BE DONE IF THEY ARE JUST USING JUPYTER GATEWAY??_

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