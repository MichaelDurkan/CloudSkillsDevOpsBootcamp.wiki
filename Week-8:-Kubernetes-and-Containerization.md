# Lecture

## Containerization

* Package Up resources
* Kernel sharing the underlying OS
* Unlike Hyper-V VMs, there is no guest OS for Containers

## Engines

* cri-o
* containerd
* docker
* LXC (Linux Only - also has LXD as its orchestration platform)

## Orchestration

* Gives you the ability to run and scale multiple applications or containers

## Orchestration Platforms

* Docker Swarm
* Kubernetes
* Mesos
* Ncher
* Nomad

## Kubernetes Core Terms

* Pod - collection of containers
* Master node - controls the deployment of pods and where the worker nodes are connected
* Worker node - where the pods are deployed to
* Cluster - collection of master and worker nodes
* Kubelet - agent that runs on every worker node. Retrieves instructions from the master node
* Etcd - stores configuration information. Must be HA to makes sure services are scheduled
* Controller - component on the master node. Controls the state of a pod
* Deployment - manages pod replication. Defines the state of the cluster
* Manifest - configuration of the application. The deployment kind will be in the manifest
* Kubectl - Command line utility that interacts with Kubernetes