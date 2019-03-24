# Kubernetes

It's Greek for "Helmsman".
Other ways people refer to it: k8s, kube, kubes

## What is it?

An open-source system for orchestrating and managing containerized workloads across a cluster of computing resources.

## Where did it come from?

Kubernetes was built at Google, leveraging the experience of previous Google container management systems called Borg and Omega. Kubernetes was open-sourced in 2014 and donated to the Cloud Native Computing Foundation (CNCF).

## What problems does it solve?

Many large systems may have dozens (or more) microservices and require thousands of containers. Kubernetes addresses many of the challenges this type of system has:

* Scalability - if I need more or less resources or instances of my services, how is that handled in a manageable, automated way?

* Reliability - how do I ensure that the system continues to function if a container or compute resource stops functioning properly?

* Iteration - when I want to change, fix, or introduce something new in my application, how can I do that in a fast, automated and seamless way?

## How is Kubernetes architected?

At its core, Kubernetes manages a group of machines as a **cluster** and creates a shared network between them. Each of the machines has a specific job in the cluster. The two types of roles a server can have are as **masters** or **nodes**.

# Masters

Masters are a group of components that form the control plane of the cluster, essentially functioning as a brain or manager. These components perform functions like:
* being the main way to connect with the cluster
* determining where workloads should be run
* managing communication between nodes
* monitoring the health of nodes

## Master Components

### etcd

* etcd is a distributed key-value data store that contains information for configuration and cluster state
* etcd functions as "source of truth" of the cluster

### kube-apiserver

* the API server is the main cluster interface for users and clients 
* it exposes a RESTful API, so many types of tools and libraries can interact with it
* this component also connects other cluster components
* users typically send manifest files to the kube-apiserver in JSON or YAML format

### kube-controller-manager

* the controller manager directs different controllers that help control the state of the cluster
* types of controllers include:
  * replication controller - makes sure that the cluster has the correct number of copies of a pod 
  * node controller - initializes nodes
  * endpoints controller - joins services and pods

### kube-scheduler

* this determines what nodes workloads will be assigned to
* it monitors the infrastructure environment to determine the capacity of each node
* the kube-scheduler watches the kube-apiserver for new manifests

## cloud-controller-manager

* this enables Kubernetes to map the resources and features of different infrastructure environments to the standard way that Kubernetes internally thinks about those resources (like storage and load balancers)
* it allows Kubernetes to make infrastructure changes, like adding new resources or cloud services
* types of controllers include:
  * node controller - initializes nodes

# Nodes

* **nodes** run workloads and use both internal resources and external services
* nodes run workloads in containers, requiring a container runtime to do so
* work instructions are sent by masters, which nodes use to create or remove containers

## Node components

### Container runtime

* a container runtime must be installed on each node
* container runtimes start, stop and manage the containers that encapsulate application workloads
* Docker is the typical runtime that is used

### kubelet

* the kubelet is the Kubernetes agent on the node
* it's installed on the Linux host
* the kubelet is the node's primary point of contact with the cluster
* the kubelet takes information from and sends information to the control plane
  * maintains the state of workloads on the node, controlling the container runtime to start or remove containers
  * takes configuration information from the etcd store, and writes information to it
  * authenticates/registers the node with the cluster
  * watches the API server for work, the is delivered in a manifest
* its endpoint is exposed on port :10255

### kube-proxy

* manages the networking on a node
* enables other components to connect with services on the node
  * inbound requests are sent to the appropriate containers

# Kubernetes Objects and Workloads