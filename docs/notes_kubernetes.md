# Concepts

- What is kubernetes?
 A container orquestator.

- What is a control pane?
A logical device that manages working nodes

- What is a kubernetes node?
A logical device that executed the tasks of the control pane.

- What is a kubernetes cluster?
A set of at least one control pane and working nodes.

- What is a pod?
One or more containers that run in a node.

- What is a deployment?
An object that explains to the control pane how to create, update and schedule instances or pods. They are auto managed by kubernetes

- What is a service?
A way to expose pod services endpoints in the network. We want to avoid using static ips specially when we are dealing with deployments.

- What is an ingress?
An object that exposes http, https outside routes to the cluster.

- What is an ingress controller?
An object that specifies the exposures.

- What is an ingress class?
Something that can be implented by many ingress controllers.


- What is the kubernetes API?
An HTTP interface to interact with the control plane

- What is kubectl?
A CLI tool to interact with the kubernetes API.

- What is the $HOME/.kube/config file?
A file to change kubectl configurations.


- What are three ways to manage kubernetes objects?
Imperative commands, imperative fies and declarative.

- What is a kubernetes object?
An entity that represents part of the state of my cluster.

- What does a kubernetes object describe?
What containerized applications are running (and on which nodes)

The resources available to those applications

The policies around how those applications behave, such as restart policies, upgrades, and fault-tolerance

- What are the two most important fields that almost every object has?
Spec and status 

- What is the spec field?
A description of an object desired state
- What is the  status?
A description of an object real state.

- What is a kubernetes namespace?
A group of entities. 


- What is an account? https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/ 
An object that represents as identification that humans can use to interact with the kubernetes API.

- What is a service account? https://kubernetes.io/docs/concepts/security/service-accounts/
https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
An indentification that can be assign to objects or pods that need to interact with the Kubernetes API or external APIS.

- What is a authorization mechanism?


- What is an annotatino?
A field or mechanism to add assign metadata to kubernetes objects. 

- What is a kubernetes volume?
A way to have persistant shared storage in pods. In practical terms, it's a shared directory.

- What is a reclaim policy?
An object that tells kubernetes what to do with a volume once is no longer used. By default it is delete.

- What is persistent volume claim? https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims
An object that represents a request for a persistent volume.

- What is an storage class? https://kubernetes.io/docs/concepts/storage/storage-classes/#storageClass%20objects
An abstraction of concrete volumes intended to be used in claims.




- Why do storage classes exist?
To define important features of our volume and allow kubernetes to create and delete concrete volumes dinamycally based on our storage classes requests.






---
WHat is helm?
Pakckage manager of kubernetes resources

What is a chart?
A package of helm that has definitions of kubernetes resources

What is a repository?
A place to download charts

What is a release?
An instance of a chart that is running in a kubernetes cluster.

What is a pod security context?
an description of security configuratios for pods

What is a pod security level?
A part of a pod securty context

----




