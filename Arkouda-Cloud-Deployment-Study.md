**Summary**

Investigate the possibility of deploying Arkouda within a cloud environment, roughly defined as follows:

1. Packaging of applications within containers, starting with Docker images
2. Deployment on Kubernetes w/ all containers and pods exclusively using the Kubernetes scheduler 
3. Support for multi-locale deployments either via 2..n dockers or a custom Kubernetes operator
4. Networking via GASNet over infiniband

All artifacts from this study in the [arkouda-cloud](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud) branch within my [Arkouda fork](https://github.com/hokiegeek2/arkouda)

**Kubernetes Deployment**

Deploying Arkouda within a Kubernetes/Docker-based environment ideally will feature the Arkouda server deployed as a StatefulSet or ReplicaSet of 1..n pods and a pip install of the Arkouda client in a Jupyter notebook environment like Jupyterhub.


**Arkouda Containerization**

The Arkouda [server docker image](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/arkouda-server-docker) extends the Chapel [GASNet smp](https://hub.docker.com/r/chapel/chapel-gasnet/) image for prototyping purposes. An important detail within the Dockerfile is the following:

```
RUN export CHPL_GASNET_MORE_CFG_OPTIONS=--enable-force-posix-realtime
WORKDIR $CHPL_HOME
RUN touch third-party/gasnet/Makefile
RUN make -j
```
Without this set of entries a timing precision error was thrown by the Arkouda server upon deployment to Kubernetes.

The Arkouda server docker build command is as follows;

```
docker build -f arkouda-server-docker -t hokiegeek2/arkouda-server:0.0.1
```

The Arkouda server docker image for this study is located [here](https://hub.docker.com/repository/docker/hokiegeek2/arkouda-server).

**Arkouda Server Kubernetes Deployment: Helm Chart**

The Arouda Server is deployed as a Docker container on Kubernetes via a [Helm Chart](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud/arkouda-server-chart). The [values.yaml](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/arkouda-server-chart/values.yaml) file encapsulates cluster-specific config parameters:

```
######################## Pod Settings ########################

releaseVersion: 0.0.5
imagePullPolicy: IfNotPresent
numServers: 1

################ Arkouda Server Configuration ################

server: 
  host: 0.0.0.0
  port: 5555
  numLocales: 1
  authenticate: false
  verbose: false
  memTrack: true
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi

```

An example helm install command from the Arkouda project root directory is as follows:

```
helm install -n arkouda arkouda-server arkouda-server-chart/
```

In this example, the Arkouda server is deployed to the arkouda namespace.

**Arkouda Client Kubernetes Deployment: Docker or pip Install**

The Arkouda client can be deployed on Kubernetes as a [Docker container](https://github.com/hokiegeek2/arkouda/blob/arkouda-cloud/arkouda-client-docker) as part of another deployment or via a pip install within a Jupyter notebook environment such as [Jupyterhub](https://jupyter.org/hub).

**Initial Integration Testing on Kubernetes**

The initial Arkouda Kubernetes deployment consisted of a single locale Arkouda server deployment coupled with a pip install of the Arkouda client within a Dask Jupyterhub deployment.

![](https://user-images.githubusercontent.com/10785153/116131275-2f14d180-a69a-11eb-9ee9-17c70ae75aeb.png)

![](https://user-images.githubusercontent.com/10785153/116131317-3e941a80-a69a-11eb-9a7e-18d0fcd3db42.png)


**Alternative Scheduler**

[Slurm](https://slurm.schedmd.com/documentation.html) is normally the choice to schedule locales in multi-locale Arkouda deployments where there's 1 locale per host. Replacing Slurm with Kubernetes to schedule a multi-local Arkouda cluster would enable a single orchestrator/scheduler for HPC as well as microservices workflows. Another possibility would be to launch a job in Kubernetes which uses the [GASNET S spawner over udp](https://gasnet.lbl.gov/dist-ex/udp-conduit/README) to launch the locales. In such a scenario, Kubernetes would register the required compute.