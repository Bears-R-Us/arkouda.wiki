**Summary**

Investigate the possibility of deploying Arkouda within a cloud environment, roughly defined as follows:

1. Packaging of applications within containers, starting with Docker images
2. Deployment via an orchestrator such as Kubernetes

**Kubernetes Deployment**

Deploying Arkouda within a Kubernetes/Docker-based environment ideally will feature the Arkouda server deployed as a StatefulSet of 1..n pods and a pip install of the Arkouda client in a Jupyter notebook environment like Jupyterhub