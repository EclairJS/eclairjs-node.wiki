**Prerequisites**
- Java 8 update 70 or higher

**Instructions**

1. Download [Apache Spark](https://spark.apache.org/downloads.html) built with Hadoop 2.6 and extract it from the archive.

2. Install [Jupyter](http://jupyter.org) (`pip install jupyter` for example)

3. Install [Apache Toree](https://toree.incubator.apache.org) (`pip install toree===0.1.0.dev8` for example)

4. Download the [EclairJS Nashorn](https://github.com/EclairJS/eclairjs-nashorn) JAR file from Maven (http://repo2.maven.org/maven2/org/eclairjs/eclairjs-nashorn/${ECLAIRJS_VERSION}/eclairjs-nashorn-${ECLAIRJS_VERSION}-jar-with-dependencies.jar) (replace `${ECLAIRJS_VERSION}` with the version you are using)

5. Download [kernel.json](https://raw.githubusercontent.com/EclairJS/eclairjs-node/master/kernel.json) and replace the following:
  - `/usr/local/share/jupyter/kernels/apache_toree_scala/bin/run.sh` with the location of your installed Apache Toree (`/usr/local/lib/python2.7/site-packages/toree/bin/run.sh` for example on OSX)
  - `"SPARK_HOME"` should point to the extracted Apache Spark directory (`spark-1.6.0-bin-hadoop2.6`)
  - `/opt/nashorn/lib/eclairjs.jar` should point at the JAR file downloaded in step 4.

6. Figure out your Jupyter data directory by running:
  ```bash
  $ jupyter --data
  /Users/youruser/Library/Jupyter
  ```
  
  Copy `kernel.json` to `kernels/eclair/` in the directory you got above.

7. Run the Jupyter Gateway:
 ```bash
 jupyter kernelgateway
 ```

8. Get EclairJS Node:<br/>
 Either run the following to clone directly from github: 
 ```bash
 git clone git@github.com:cfa/eclair-node.git
 cd eclair-node
 npm install
 ```
 **or**<br/>
 Install the npm package for your node application from:<br/>
 [https://www.npmjs.com/package/eclairjs](https://www.npmjs.com/package/eclairjs)

9. To test EclairJS Node is running use: 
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