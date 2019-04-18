# References I've used:
* [Digital Ocean: An Introduction to Kubernetes](https://www.digitalocean.com/community/tutorials/an-introduction-to-kubernetes)
* [ReactiveOps' Kubernetes 101 Workshop: Deploying a Simple Web App onto Kubernetes](https://reactiveops.com/blog/kubernetes-workshop-how-to-get-up-and-running-on-kubernetes)
* [Getting Started with Kubernetes: Nigel Poulton's course on Pluralsight](https://www.pluralsight.com/courses/getting-started-kubernetes)
* [Kubernetes Deep Dive: Nigel Poulton's course on A Cloud Guru](https://acloud.guru/learn/kubernetes-deep-dive)

# Kubernetes

It's Greek for "Helmsman".
Other ways people refer to it: k8s, kube, kubes

## What is it?

* An open-source system for orchestrating and managing containerized workloads across a cluster of computing resources.
* It's a layer that sits on top of VMs, with a rich API and extensive set of primitives.
* Kubernetes has become an application orchestrator, not just a container orchestrator.
* It works particularly well with "cloud-native" applications.
  * cloud-native applications - built from small, interactive services that come together to form a meaningful application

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

* Managed Kubernetes services (like GKE, EKS and AKS) typically manage the control plane and the nodes that they run on.

## Master Components

### etcd

* etcd is a distributed key-value data store that contains information for configuration and cluster state
* etcd functions as "source of truth" of the cluster
* it's the only part of the control plane that is stateful
  * if you run this on your own in production, make sure it can scale

### kube-apiserver

* the API server is the main cluster interface for users and clients 
* it exposes a RESTful API, so many types of tools and libraries can interact with it
  * all requests to alter cluster elements go through the API server
  * it uses HTTP standards and verbs to perform CRUD-style operations, like GET, POST, PATCH, UPDATE, PUT and DELETE

* this component also connects other cluster components
  * most of the traffic in the cluster is system components speaking to each other through the API
* components of applications are defined by or utilize resources on the API 
  * users send manifest files to the API servier in JSON or YAML format

* the API used to be a monolith, with a Core API group
* the API is now split into multiple API groups, each managed by a SIG, including core, apps, authorization and storage API groups

* Users can interact with the API server both _imperatively_ (using commands to directly make changes to cluster elements) or _declaratively_ (communicating a desired state, and letting the control plane take the required implementation actions).
* It's preferable to make changes _declaratively_ by posting YAML or JSON files to the API server.
* These files can serve as living application documentations.

Sample API Interaction Process:
1. Define parts of apps in YAML or JSON files
2. Use `kubectl` to post files to the API
3. If the request authenticates, a "record of intent" is created in the persistent store (etcd)
4. The new record of intent alters the desired state of the clusters.
5. Elements of the control plane alter the cluster to reflect the desired state.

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

### cloud-controller-manager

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

* Users do not interact with pods directly, instead they use other Kubernetes object primitives
* they are resources in the API that are deployed as objects
* these primitives are generally defined declaratively and posted to the API server through YAML or JSON files that serve as manifests
* when a manifest has ​`apiVersion`​ and ​`kind​` fields it is defining a Kubernetes object

## Labels and Annotations 

### Labels

* labels are semantic tags, used in manifests, that provide selection criteria to Kubernetes objects
* they are defined in key-value pairs, and each object can only have one value per key
* examples include name, version, development stage
* they are used to target specific instances for things like management and routing:
  * controller-based objects use labels to determine which pods they should operate on
  * services use labels to determine which pods requests should be routed to

### Annotations

* annotations are similar to labels in that they attach information to objects as key-value pairs
* they tend to be less structured than labels, adding metadata that is not useful for selection 
 
# Kubernetes Networking

## What makes networking important in applications that are composed of microservices?

* Monolithic applications have one IP and and manual DNS entries
* In applications with microservices:
  * each microservice has a discrete network endpoint
  * a solid, dynamic DNS is needed for microservices to find each other
  * the network must be highly dynamic and scalable
  * services should be able to found reliably with a solid service discovery

## What makes networking particularly complicated in Kubernetes?

* To handle things like scaling, self-healing and rolling deployments, endpoints for resources like pods and instances must be able to be spun up or removed at any time.
* The network must be able to accommodate endpoints that can churn seamlessly. 

## Rules in Kubernetes networking:

* All nodes can talk to each other
* All pods can talk to each other (without NAT)
* Every pod gets its own IP address

## Layers of networks in Kubernetes

### Node networks

* Kubernetes does not implement it
* Nodes typically listen on port 443 (HTTPS)

### Pod networks

* utilizes a *CNI* - Container Network Interface
  * Kubernetes presents a network plugin interface
  * third parties provide plugins, like Flannel and Calico, that implement the pod network
* it's a large, flat network overlay that stretches across all nodes
  * each node gets a subset of allocated addresses
  * every pod has an IP on the network from its node's subset
  * all pods and nodes can see the IP, and it's the address that the pod uses to see itself

### Service networks

* where service object IDs exist
* it's different from a typical network, in that it doesn't have interfaces or roots
* kube-proxy writes IPVS/IPTABLES rules that connect the service IP to pod addresses on the pod network
* since Kubernetes 1.2, the default has been to run kube-proxy in IPTABLES mode
  * this doesn't scale well, as it's really a packet filtering tool for firewalling and not a load balancer
* since Kubernetes 1.11, kube-proxy has also been run in IPVS mode
  * it scales better, as it uses the Linux kernel IP Virtual Server and is a native Layer-4 load balancer

Example Flow
* a Pod sends traffic to a service via its name
* DNS responds with the service's IP address
* the Pod sends packets to the virtual ethernet interface
* the interface doesn't know where the IP addres is, so it sends it to its default gateway
  * this is a Linux bridge called cbr0 (custom bridge zero), equivalent to Docker0
* the gateway/bridge sends the packets upstream to the node's eth0 interface
* the packets are processed by the host's kernel, which sees the IPVS/IPTABLES rules for the address
* the packet is sent to the pod IP attached to the rule for the service IP

# Services

* **services** are stable abstraction points for a group of pods
* pods are ephemeral, and when they are created or removed their IP addresses can come, go or be reassigned
* in order for components on a pod to be accessed in a stable way, service objects provide a static IP for a set of pods
  * services keep track of pods by using label selectors to match the labels of pods
  * traffic hits services instead of hitting pods directly
* service objects provide a static IP for a set of pods, keeping track of the pods it services with labels
  * a service's IP address does not change for the life of the service
  * the IP addresses are is registered with the cluster's built-in or add-on DNS
* **endpoint** objects are created when services with a label selector are created
  * endpoints list all the pod IPs and ports for the pods with labels that match the label selector
  * endpoints have the same name as their associated service objects

## Types of services:
* ClusterIP
  * the service has an IP address that's only visible within the cluster
  * this is the default service type (if a service type is not specified in the manifest file)

* NodePort
  * gets a cluster IP
  * gets a cluster-wide port that is accessible inside and outside of the cluster
  * by appending the NodePort value to the IP of any node, the service will be accessed and traffic routed to all the pods that it serves
  * the default NodePort values are from 30000-32767

* LoadBalancer
  * provisions a cloud provider's load balancer and integrates it with the service on the cluster
  * traffic is typically proxied to a NodePort service

# Pods

* they are defined in the core API group 
the atomic unit of scheduling in Kubernetes, meaning they are the smallest thing that can be deployed
* they always exist on a single node
* contain one or more containers that work closely together, have the same life cycle, and are managed together
  * an example is a web server and a "sidecar", or helper container, like a log scraper
* they share a single IP address and local network
* more pods are spun up to have more copies of a container
* pods are considered available when all containers in them are spun up
* pods are designed to be mortal - they are built, they run, they die
* if a pod dies, a new pod is created to take its place
* pods can be deployed in multiple ways: directly with a pod manifest file, through replication controllers, or through deployments

### Elements of pod manifest files:
* apiVersion
* kind (what kind of object to deploy - i.e. "Pod")
* metadata
* spec (defines what is in the resource)
  * container name
  * container image
  * ports

# Replication Controllers and Replication Sets

## Replication Controllers

* used to both define pod templates and maintain a specified number of pod replicas in a cluster
* they are able to spin up pods directly, because they contain templates that act as pod definitions
* in case a pod or its host fails, controllers will start new pods to match the required number of replicas
* replication controllers will start or remove pods if its configuration changes
* they can perform **rolling updates** on a set of pods, removing and starting versions one pod at a time

### Elements of replication controller's manifest files:
* apiVersion
* kind (Replication Controller
* metadata
* spec (defines what is in the resource)
  * replicas (number of replicas)
  * selector (select pods with a specific label)
  * template (pod template)

## Replication Sets

* **ReplicaSet** - an object that takes care of scaling mechanics ordered by deployments
  * they are designed to be used with higher level objects, like deployments, for functions like rolling updates
  * they sit between a deployment and a pod, and are managed by the deployment

# Deployments

* deployments wrap around pods, and are used to handle scaling and new releases and updates
* a deployment manages one type of pod 
* deployments use replication sets as a foundation, and add features to manage the life cycle of pods
* changing a deployment's configuration enables it to do things that replication controllers either couldn't at all, or required a completely new manifest file:
  * change replica sets
  * handle application version changes
  * track event history
  * automatically handle rollbacks
* an update creates a new ReplicaSet, adding new pods to it while removing pods from the previous ReplicaSet
* changing elements in the manifest file's template field, like container image, will trigger a rolling update
  * if an update is applied when another update is in process, the new update will take over
  * when a new update is applied, the previous ReplicaSet object stays in the configuration to assist in the event of a rollback

## Elements of Deployment manifest files

* the strategy field shows how to update the live app
  * type: RollingUpdate - a sequence of spinning up the desired version of pods and spinning down the previous version
  * maxSurge - the number of pods allowed beyond the desired state when performing an update
  * maxUnavailable - the number of pods allowed below the desired state when performing an update
* minReadySeconds - the time to wait after bringing up a new pod before bringing up the next pod
  * it gives pods time to come up and have health checks before new ones are created
* select.matchLabels - tells the deployment to select pods with that label
* template.metadata.labels - the label that each pod that the deployment starts has

# Storage in Kubernetes 

* data should be abstracted away and decoupled from pods in Kubernetes
  * if a pod is destroyed, its associated data won't be
  * when containers are restarting, it is difficult to make sure data can continue to be available and shared
* container runtimes often have inflexible functions to attach persistent storage to containers
* Kubernetes addresses persistent storage with:
  * standards-based support for file and block types
  * plugins for backend storage
  * an API
* Storage backends, like EBS, should handle all the specs of storage:
  * speed
  * ability to be replicated
  * whether it should be read-only, read-writeable, etc.
  * resiliency
  * secure (it can store sensitive data, and be deleted when it's no longer being used)
* Kubernetes should just provide an interface for pods to consume storage resources

## Container Storage Interface (CSI)

* before the CSI, storage systems and the Kubernetes PersistentVolume subsystem connected through an interface that was part of the core Kubernetes code
  * any updates or bug fixes were tied to Kubernetes releases
  * external code, like vendor specific drivers, had to be maintained in Kubernetes
  * all drivers had to be open-sourced, which was a challenge for some storage providers

* CSI is open-standard, independent interface that is not bound to Kubernetes
  * it aims to enable plugins to work with different orchestrators (like Docker Swarm)
  * all code to hook storage systems to Kubernetes is decoupled from the core code
  * Kubernetes maintainers no longer have to be concerned with external, 3rd party code
  * storage providers can update releases themselves, and the code does not have to be open sourced

## Kubernetes PersistentVolume Subsystem
 
### PersistenceVolume subsystem objects:
* PersistentVolume (PV) - storage resource
* PersistentVolumeClaim (PVC) - the app's ticket to use the PV
* StorageClass (SC) - implements storage in a dynamic and scalable way

### PersistentVolumes (pv)

* **volumes** are a place to persistently store data
* PersistentVolumes are a Kubernetes abstraction that enables shared data at the pod-level, all the pods' containers can access it
* through a CSI, these are how external storage resources are made available in a Kubernetes cluster 
  * storage backends (like file services, block services and Portworx) hook into Kubernetes through CSI plugins
  * Kubernetes creates PersistentVolumes with attributes like size and IOPS
  * they can reflect different tiers on a storage backend
* PersistentVolumes can include access modes:
  * RWO (ReadWriteOnce) - only one poad can read or write to the pv at a time
  * RWM (ReadWriteMany) - multiple pods can read or write to the pv at the same time (only NFS supports this)
  * ROM (ReadOnlyMany) - multiple pods can read the pv at the same time
* if a container in the pod fails, the shared files can still be used by other containers within the pod
* a pv will only be deleted under specific conditions

### PersistentVolumeClaims (pvc)

* **PersistentVolumeClaim** - resource in the API that is used by pods to claim a pv and to mount it
* they can be used by a pod if certain pvc fields match fields in a pv:
  * accessModes
  * storageClassName
  * the capacity is less than or equal to what is defined in the pv (if it's greater the claim will remain in a pending state)
* reclaim policy - what happens to a pv when a claim is released
  * Delete - the pv is deleted and, if possible, the storage backend object as well
  * Retain - the pv and its data remain even if a pod is removed (this is the default policy)

### StorageClasses (sc)

* **StorageClass** - an API resource that relates to a specific storage backend by referencing a plugin
  * the name field is how it's referenced by a pvc
  * the provisioner field references the specific plugin (i.e. aws-ebs)
  * the parameters field shows how to build the volume on the back-end
  * the annotations field can set the class as a default
* when a pvc asks a StorageClass for storage, both the back-end resource and pv are created
* if a sc is not defined, Kubernetes uses a default sc that comes with the cluster
* the PV Subsystem Control Loop watches the API server for new pvc objects, then actions it if it finds one

# Automatic Scaling

* Kubernetes scaling mechanisms look at different load metrics, including:
  * CPU
  * memory
  * number of messages in a queue
  * open connections

## Types of Autoscalers:
* Horizontal Pod Autoscaler - increases and decreases the number of pods based on demand
  * specifically, it increases the replica count in a deployment object
* Cluster Autoscaler
  * spins up and removes nodes based on their capacity to run pods
  * if there is not enough capacity for new pods, they remain in a pending state
* Vertical Pod Autoscaler
  * watches pods and makes resource recommendations

## Horizontal Pod Autoscaler
* **Horizontal Pod Autoscaler (hpa)** - a resource in the API that determines when pod scaling should take place
* they don't scale pod numbers directly, but observe pod load metrics and change the number of replicas in a deployment
* there is one hpa per deployment, and hpas target deployments by name
* for hpas to work, deployments must include pod resource requests:
  * 1 cpu on the system = 1 cpu in Kubernetes
    * cpu resources are broken in millicores - .2 cpu, or 20% of its capacity, is 200 millicores
  * spec.containers.resources.requests.cpu = 0.2 - the container requests a node where it has room for 20% of a CPU's capacity
* hpas set target resource utilizations:
  * i.e. ​targetCPUUtilizationPercentage: 50​ - pods use no more than 50% of their requested CPU utilization
  * autoscaling/v1 API only supports CPU utilization metrics
  * autoscaling/v2 API supports multiple metrics, including CPU, memory and custom metrics
* Example workflow:
  * a deployment has a requested utilization of 20% of a CPU
  * the hpa targeting the deployment has a target utilization percentage of 50% of the requested utilization, which in this case is 10% of the CPU's capacity 
  * if the hpa sees the pod's utilization exceeding 10% of the CPU's capacity, the hpa will increase the number of replicas in the deployment
  * this alters the desired cluster state, triggering the creation of a new pod
* to ensure that scaling isn't triggered by brief spikes in load, limits can be set between scaling operations (i.e. 5 minutes)

## Cluster Autoscaler (ca)

* managed Kubernetes services often have this capability
* the ca makes calls to the cloud provider's autoscaling node APIs to spin up and take down nodes
* the ca works based on container resources that have been requested, instead of what is actually being used
  * pods must be configured with resource requests for this to work
* they are based on **node pools** - a set of nodes with identical specifications
  * this is like an autoscaling group, but provided by the Kubernetes service (as opposed to a default cloud autoscaling group)
* each node pool is given a minimum and maximum number of nodes that it can have
* nodes are added if the ca sees pending nodes
* the ca checks the cluster every 10 seconds
* to account for rapid spikiness, the ca can have throttling limits for things like removing nodes (i.e. waiting 10 minutes before bringing a node down)

# RBAC and Admission Control

## Why is authentication, authorization, and admission control important in requests to the API?

* Everything in Kubernetes is modeled as an API object, and everything revolves around the API server - like adding and updating objects.
* There are many options to keep the API server locked down.

## Steps for interacting with the API

* A client (like kubectl, kubelets and control plane components) makes an HTTPS request to the API
* The request is sent with a certificate that is created by the installer (i.e. a managed service or self-installation)
* The **authN**, or authentication phase, confirms the user is who it says it is
* The **authZ**, or authorization phase, is managed by RBAC and determines if the user is able to perform the requested action
  * RBAC has been available since K8s 1.6, and GA since K8s 1.8
  * it's a "deny-by-default" system: everything is locked down when it's enabled, and all access has to be explicitly defined
* Admission Control modifies and validates requests:
  * Modification/mutation: i.e. pods going to a specific namespace get a specific label, images are only pulled from a specified repo
  * Validation: validates objects or requests
* Schema validation - additional object validation
* the request is persisted to etcd and instantiated on the cluster

* the API interaction steps assume requests to the API server through a secure port
  * some installations have an insecure port on the master, enabling bypassing authN and authZ
  * this should be disabled in production

## Authentication (authN)

* Steps:
  * Client sends a request with credentials
  * the authentication module determines if the user is authorized
    * the credentials are validated by an external system

* Authentication options include:
  * bearer tokens
  * client certs
  * bootstrap tokens
  * external systems through Open ID Connect (like IAM and Active Directory)

* all users must be created and managed externally to Kubernetes
  * Kubernetes does not store and manage user accounts

* Example client certificate scenario:
  * clusters get a CA
  * CAs are used to mint user certificates
  * user names are embedded in the certificate's CN property, groups are listed as organizations ('o' property)
  * a kubectl context is created so all commands include the certificate
  * when requests are posted to the API server, the embedded certificate is checked against the CA

* Service Accounts - used for system components (i.e. kubelets and control plane components) to authenticate with the API server
  * stored in Kubernetes, mainly in the Kubesystem namespace
  * managed be Kubernetes
  * credentials are stored in secrets
  * they can be managed - i.e. every object in the namespace can have its own service account, or just one service account per deployment
  * every pod and every object in the control plane is associated with a service account

## Authorization (RBAC)

* even if a user is authenticated the user is not authorized to perform any actions unless allow rules are created
* often more than one of these is configured, like RBAC and Node
  * Node authorizes nodes, providing rules like least privilege for nodes
* RBAC uses a subject + verb + resources format:
  * Which **users** are able to perform which **actions** (i.e. get, watch, update) on which **resources** (i.e. deployments, pods, services)?
* when a cluster is created, a context is created with a user and admin permissions

### RBAC Roles and RoleBindings ###

* RBAC Roles and RoleBindings - the objects needed to give permissions
  * REST resources in the API
  * rbac.authorization API group
* **RBAC Role** - a collection of permissions
  * REST resource in the API
  * rbac.authorization API group
  * has a name and namespace
  * rules: what a user can do with certain resources, and what apiGroups the resources belong to
* RBAC RoleBinding - binds a user to a RBAC role
* **RBAC ClusterRoles/ClusterRoleBindings** - Roles and Rolebindings that are not restricted to a namespace
  * a ClusterRole can be defined, but a user can be bound to it through a RoleBinding in only one namespace

## Admission Control

* policy enforcement - i.e. pods in a namespace get specific labels
* admission control web hooks - enable writing of external admission controllers
* mutating - modifies requests
* validating - validates requests
* each component must approve a request, otherwise it will not go through
* example: PodSecurityPolicy - lists things pods have to conform to to run on the cluster


## Stateful Sets

* used when applications have requirements for:
  * deployment ordering
  * persistent data
  * stable networking
* an example are databases, that must have access to the same persistent storage volumes if they are rescheduled to a different node
* they give a stable networking identifier number for a pod that persists if the pod needs to be rescheduled on another node

## Daemon Sets

* pod controllers that run copies of pods on all (or a subset) of a cluster's nodes
* the pods they run handle functions like node maintenance or node services:
  * collecting/forwarding logs
  * aggregating metrics
  * services that enhance what the node is able to do
* these controllers are often more flexible than other controllers:
  * they can run pods on hosts like master servers, that might be unavailable to other controllers for pod scheduling

## Jobs and Cron Jobs

### Jobs

* run a set number of pods and makes sure they complete
* workloads that have a fixed lifecycle or task-based workflow
* their containers exit once work is completed
* used for one-off workloads or batch processing

### CronJobs

* similar to Unix-type cron daemons that run scheduled scripts
* used to schedule jobs at a future time and/or on a recurring schedule

# Other Objects

* ResourceQuota - used to set resource limits on namespaces (i.e. object counts, CPU usage)
* CustomResourceDefinition - build your own resource, like an app you use a lot, and have it deployed as a standard K8s object



