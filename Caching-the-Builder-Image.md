When running jobs on CI servers, they typically spin up a node to run the job in and terminate it when it's not needed anymore. That means that many times `dockerized exec` is running on a "fresh" node and the builder image does not exist. Before running the command, Dockerized will build the image automatically. However, this can be wasteful since it will have to do this on every "fresh" CI node.

To address this, since version 0.11.0 Dockerized supports "caching" the build image in a remote repository. Simply add the image identifier in the `.dockerized/docker-compose.dockerized.yml` file:

```diff
 version: '2'
 services:
   dockerized:
+    image: my-project-builder:latest
     build:
       context: .
       dockerfile: Dockerfile.dockerized
```

Build the image by running some command, e.g. `dockerized exec true`, and then push it to the remote repository:

```sh
dockerized push
```

The next time `dockerized exec` is run it will first pull the image. If it matches the image defined in `.dockerized/Dockerfile.dockerized` it will skip building it.