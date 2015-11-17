1. Follow the instructions under [Build from Source](https://github.com/EclairJS/eclairjs-nashorn) in the Nashorn project README to build the Eclair Nashorn Jar.

2. Modify kernel.json under Nashorn project root (eclairjs-nashorn):
 * Edit kernel.json ```<absolute path to sparkkernel executable>``` to be ```/Users/<yourName>/local/bin/sparkkernel```
   * Make sure you have the latest version of [Spark Kernel](https://github.com/ibm-et/spark-kernel)
 * Copy ```target/eclairjs-nashorn-0.1.jar``` to  ```~/local/kernel/kernel-0.1.5-SNAPSHOT/lib/```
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
 You should see console output, and in the gateway process also
 ```bash 
 Starting WebSocket: ws://127.0.0.1:8888/api/kernels/0188e01a-de69-4c09-8588-158535782941
 got kernel
 Success: [ [ 35, 'of' ],
 [ 30, 'the' ],
 [ 21, 'and' ],
 [ 19, 'be' ],
 [ 19, 'to' ],
 [ 16, 'a' ],
 [ 15, 'will' ],
 [ 13, 'freedom' ],
 [ 13, 'from' ],
 [ 12, 'i' ] ]
 ```