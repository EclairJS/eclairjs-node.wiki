This short guide should serve to get you up and running with **EclairJS Node**.  <a href="#getting_started">Click here</a> to get **EclairJS Node** up and running.

## What is **EclairJS Node**?

EclairJS Node is a JavaScript version of the [Apache Spark API](http://spark.apache.org/docs/latest/api/java/index.html) intended for development within NodeJS applications.  Within a NodeJS app, the developer can bring together big data in JOSN format from a vast variety of both batch and steaming data sources that can be passed easily to the UI with all the heavy lifting done by Apache Spark.  It uses the [Spark Kernel](https://github.com/ibm-et/spark-kernel/) as a proxy to an Apache Spark Cluster.  It is **dependent** on the other component to the **EclairJS** project, **EclairJS Nashorn**.

## Getting Started with _EclairJS Node_
<a name="getting_started"> </a>
To get started with **EclairJS Node** and explore it's capabilities you can either:

* Take the easy route and use the <a href="#docker">Docker container</a> for this project or 
* <a href="#manual_setup">Manually setup</a> the pieces you will need to develop a NodeJS application with **EclairJS Node** Jar from scratch.

### Using the Docker Container
<a name="docker"> </a>
A [Dockerfile](https://docs.docker.com/reference/builder/) exists for this project and can be used to start a Docker container.  Once running, everything you need to interact with and explore **EclairJS** will be running for you with virtually no setup overhead.  It is the fastest way to get up and running with **EclairJS**.

**Please see our section on [Using the Docker Container](Using-the-Docker-Container) to get started.**

### Manually Setting Up EclairJS Node
<a name="manual_setup"> </a>
**Please see the [Build and Package](Build-and-Package) section if you choose to go the manual route.**

### Running the EclairJS Node example(s)

Once the basic test passes and you know you have EclairJS-Node correctly setup you can follow the NodeJS example provided with this project to create your own NodeJS [Express](http://expressjs.com/) application. 

#### To run the visual wordcount example

Start in the parent directory where you cloned the **EclairJS Node** project or in the Docker Container under _&lt;path_to_eclair-node_root&gt; once we finalize_.

```bash
cd eclairjs-node
node install express
cd examples/wordcount
node --harmony index.js
```

Then point your browser to [`http://localhost:3000/`](http://localhost:3000/)