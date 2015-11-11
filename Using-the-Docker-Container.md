**EclairJS** can be run in a docker container using Docker 1.8+. You can either download a [Docker image](https://hub.docker.com/r/cloudet/eclairjs/) from [DockerHub](https://hub.docker.com/) (the docker image on docker hub is cloudet/eclairjs) by running:
```bash
docker pull cloudet/eclairjs
docker run -p 8888:8888 -i -t cloudet/eclairjs:latest ipython notebook --no-browser --NotebookApp.ip=0.0.0.0
```

This will download the pre-built Docker image start the Notebook server.

To run the rddtop10 against a local docker image
```bash
export JUPYTER_HOST=??.??.??.?? (your docker ip)
export JUPYTER_PORT=8888
node examples/rddtop10.js ./dream.txt
```

You can also access the Notebook GUI by pointing a browser to {docker ip}:8888.  Create a new notebook by selected ```New``` -> ```Spark 1.4.1 (JavaScript)```.


_Tips to tweaking their environment??_

## The Docker Container Environment

The docker container will provide you with the following:
* Spark Kernel
* EclairJS Nashorn JAR
* EclairJS Nashorn REPL (??? _DID WE ADD BIN DIR??_)
* Jupyter Gateway
* Notebook Server

_Tips to using their environment e.g. finding, changing examples, etc._