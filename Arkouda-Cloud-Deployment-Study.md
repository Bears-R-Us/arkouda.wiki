**Summary**

Investigate the possibility of deploying Arkouda within a cloud environment, roughly defined as follows:

1. Packaging of applications within containers, starting with Docker images
2. Deployment via an orchestrator such as Kubernetes
3. Support for multi-locale deployments either via 2..n dockers or a custom Kubernetes operator
4. Networking via GASNet over infiniband

All artifacts from this study in the [arkouda-cloud](https://github.com/hokiegeek2/arkouda/tree/arkouda-cloud) branch within my [Arkouda fork](https://github.com/hokiegeek2/arkouda)

**Kubernetes Deployment**

Deploying Arkouda within a Kubernetes/Docker-based environment ideally will feature the Arkouda server deployed as a StatefulSet or ReplicaSet of 1..n pods and a pip install of the Arkouda client in a Jupyter notebook environment like Jupyterhub.


**Arkouda Containerization**

The Arkouda server Docker image extends the 