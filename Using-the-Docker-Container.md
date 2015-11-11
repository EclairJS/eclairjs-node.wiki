**EclairJS** can be run in a docker container using Docker _VERSION???_+. You can either download a [Docker image](_Dockerhub URL_) from [DockerHub](https://hub.docker.com/) (the docker image on docker hub is cloudet/eclairjs) or use the Dockerfile included in the root of this project by running:
```bash
docker run -? -? eclair-node
```

To run the rddtop10 against a local docker image
```bash
export JUPYTER_HOST=??.??.??.?? (your docker ip)
export JUPYTER_PORT=8888
node examples/rddtop10.js ./dream.txt

```

NOTE JACKIE: This text  maybe should be somewhere else, since you don't need docker to do it

To run the rddtop10 against a the eclair test server 
```bash
export JUPYTER_HOST=eclairjs.cloudet.xyz
node examples/rddtop10.js ./dream.txt

```


_Tips to tweaking their environment??_

## The Docker Container Environment

The docker container will provide you with the following:
* Spark Kernel
* EclairJS Nashorn JAR
* EclairJS Nashorn REPL (??? _DID WE ADD BIN DIR??_)
* Jupyter Gateway
* Notebook Server

_Tips to using their environment e.g. finding, changing examples, etc._