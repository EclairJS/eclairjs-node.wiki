**Prerequisites**

- [Apache Toree](https://github.com/apache/incubator-toree)

 ```bash
 export APACHE_SPARK_VERSION=1.6.0
 make dist
 sbt publishM2
 ```

Instructions:

1. Follow the instructions under [Build from Source](https://github.com/EclairJS/eclairjs-nashorn) in the Nashorn project README to build the Eclair Nashorn Jar.
 - Note: Run ```mvn package -Pnotebook``` instead of just ```mvn package```

2. Edit kernel.json under Nashorn project root (eclairjs-nashorn) and update:
 ```bash
 <path to incubator-toree distribution>/bin/toree-kernel]
 "SPARK_OPTS": --jars file:<path to nashorn jar>]
 "SPARK_HOME": <path to spark 1.6.10 distribution>
 ```

3. Copy kernel.json to ```~/.ipython/kernels/eclair/kernel.json``` 
   * Gateway 4.0.0 and higher uses ```~/Library/Jupyter/kernels/eclair```

4. Setup and run the Jupyter Gateway:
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
 _Note: If you get an error ```API request failed (404): null``` when running your node app shutdown the kernelgateway try this instead:_
 ```bash
 jupyter notebook --no-browser
 ```

5. Get EclairJS Node:<br/>
 Either run the following to clone directly from github: 
 ```bash
 git clone git@github.com:cfa/eclair-node.git
 cd eclair-node
 npm install
 ```
 **or**<br/>
 Install the npm package for your node application from:<br/>
 [https://www.npmjs.com/package/eclairjs](https://www.npmjs.com/package/eclairjs)

6. To test EclairJS Node is running use: 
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