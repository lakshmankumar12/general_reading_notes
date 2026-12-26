# links

youtube link: https://www.youtube.com/watch?v=d6WC5n9G_sM&ab_channel=freeCodeCamp.org&t=922
        Current at 22min (edit the t=1320)

https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/
https://kubernetes.io/docs/concepts/overview/components/
https://kubernetes.io/docs/reference/kubectl/cheatsheet/
https://kubernetes.io/docs/concepts/architecture/nodes/

Wiki has the info pretty laid out - https://en.wikipedia.org/wiki/Kubernetes

Good read on other tools in the kubernetes ecosystem: https://www.densify.com/kubernetes-tools

Book: Kubernetes in action, chapter 4

# Main componenets of Kubernetes

* pod: minimum deployment unit in kubernetes.
    * may have one or more containers. Usually one is common.
    * a pod has to be on the same server.
    * ephemeral, disposable (keep this in mind when designing your application)
    * not restarted by scheduler by itself
    * all continers in the pod share the shared-volumes and network-space.
    * has its own ip address and reacheable from rest of the system
        * outside world access isn't always turned on unless configured.
        * within the pod, localhost can used by containers to communicate with each other
        * this allows other instances of the app to bind to the same port on different pods.
* Node:
    * collection of pods.
    * (one machine - physical or virtual or even a umbrella container (eg: minikube-with-docker-engine))
* Flat inter-pod network
    * There is one network that spans across all nodes, in which every pod is a member of.
* Cluster: Collection of nodes.
    * Typically all in same data-center
        * but technically the nodes can be anywhere though.
    * has one master node and other worker nodes
        * Highly available clusters have more. To study later.
    * master node:
        * See the section control-plane components on this.
    * worker node. The first 3 are mandatory in all nodes.
        * kubelet
            * the main-brain inside the node
            * agent that runs on each node communicating with api-server
                * takes the pod-spec and ensures containers are running accordingly
            * executes pod-containers via container engine
            * mounts and run pod-volumes and secrets
            * executers health status of pods/volumes and reports back to api-server
        * container runtime
            * docker or whatever
        * kube-proxy
            * manages the networking and connections
            * reflects services as defined on each node
            * network stream or round-robin forwarding across a set of backend containers
            * 3 modes
                * User-space mode
                * iptables mode
                * ipvs mode
        * Actual pods
* spec, state
    * spec tells the desired state of the system


Instead of telling Kubernetes exactly what actions it should perform, you’re
only declaratively changing the desired state of the system and letting
Kubernetes examine the current actual state and reconcile it with the desired
state. This is true across all of Kubernetes

## Control plane components

* api-server
    * front-ends all kubectl commands
* cluster store(kv)
    * runs etcd
* scheduler
    * assigns pods to nodes
* controller
    * see below

### controller

* Logically, each controller is a separate process, but to reduce complexity,
  they are all compiled into a single binary and run in a single process.

Some types of these controllers are:

* Node controller:
    * Responsible for noticing and responding when nodes go down.
* Job controller:
    * Watches for Job objects that represent one-off tasks,
      then creates Pods to run those tasks to completion.
* EndpointSlice controller:
    * Populates EndpointSlice objects (to provide a link between Services and Pods).
* ServiceAccount controller:
    * Create default ServiceAccounts for new namespaces

* cloud-controller-manager
    * Embeds cloud-provider logic.
    * Runs specific code that is relevant to the provider env. Not started if you
      run kubernets in your premises or learning env.
    * Has the following pieces
        * node controller
        * route controller
        * service controller

* Replication Controller
    * Older. Now use replicaset
* ReplicaSet
    * Ensures specified number of pods are running at all times
* Deployments
    * mm.. deployments manages replica-sets which in turn manages pods
    * pause(updates) and resume use-cases.
* daemonset controller
    * ensures all nodes run a specific pod
* Services
    * Allow connectivity between one set of deployments with another
      in a seamless way by anchoring the IP to use.
        ```
                                            +---> Backend Pod 1
                                            |
        FrontEnd Pod ---> Backend Service --+---> Backend Pod 2
                                            |
                                            +---> Backend Pod 3
        ```
    * Can be internal or external.
        * External exposes a node-ip:node-port
        * Load balancer: exposes a application to internet

# Kubernetes Objects

* Kubernetes objects are persistent entities in the Kubernetes system.
* Kubernetes uses these entities to represent the state of your cluster.
* Specifically, they can describe:
    * What containerized applications are running (and on which nodes)
    * The resources available to those applications
    * The policies around how those applications behave, such as restart
      policies, upgrades, and fault-tolerance
* A Kubernetes object is a "record of intent"--once you create the object,
  the Kubernetes system will constantly work to ensure that object exists.
* By creating an object, you're effectively telling the Kubernetes system
  what you want your cluster's workload to look like; this is your
  cluster's desired state.

We use kube-api (using kubectl or client-libs) to create, modify, delete
objects.

* Every object has a
    * object spec
        * the desired state, the config for the object.
    * object status
        * current runtime state.

## Sample object definition

```yaml
apiVersion: apps/v1             ## Which api version to use to talk with kubernetes
kind: Deployment                ## What type of object this is
metadata:                       ## Data that helps uniquely identify the object,
                                ## including a name string, UID, and optional namespace
  name: nginx-deployment
spec:                           ## Desired state of object. Very object specific
  selector:
    matchLabels:
      app: nginx
  replicas: 2                   # tells deployment to run 2 pods matching the template
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80

```

## object attributes

* Name
    * unique for a given kind of object at a time.
    * Eg: podname
* UIDs
    * unique across whole cluster, even after their lifetime.
    * helps tracking historic uniqueness.

### labels

* Part of the metadata
* Good way to organize resources
* Key-value pairs that the core system doesn't care, but are of
  significance to user
* used later in label-selectors
* args for kubectl
```
--show-labels
-L label_name1,label_name2
-l label_name           # has that label
-l '!label_name'        # doesn't have that label
-l label_name=value     # has a label with that value
-l 'label_name!=value'  # has a label != that value
-l 'label_name in (value1,value2)'  # ...
-l 'label_name not in (value1,value2)'  # ...
-l 'cond1,cond2'        # where each cond is any of as above.

```

### Annotations

* Part of metadata
* again key-value pairs
* But there are no annotation selectors
* Help is solidifying fields before they becomes fields.
* labels typically have short values, while annotations can be long values

## Pod States

* Pending - accepted by kubernetes system. (i (likely downloading images)
* ContainerCreating
* Running
* Succeeded
* Failed
* CrashLoopBackOff

## PodSpec

* Yaml file that describes a pod

### Sample file

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: first-pod              ## container inherit this as their hostname
  labels:
    project: qsk-course
spec:
  containers:
    - name: web
      image: educative1/qsk-course:1.0
      ports:
        - containerPort: 8080
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8081
      volumeMounts:
        - name: html
          mountpath: /usr/share/nghttp
  ## other specs
  nodeSelector:  # runs this pods only in nodes matching the label-selector
    gpu: "true"
```


## Deployment / ReplicaSet

* Resource object that defines how pods should be started
* Helps in the self-healing goal of kubernetes
* A deployment is a collection of replica-sets
* When you update a image, the current replica-sets are replaced with new ones.

### Sample deployment file

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: anything-say-ngnix-deployment
spec:
  replicas: 2                # tells deployment to run 2 pods matching the template
  selector:
    matchLabels:
      app: ngnix-app
  template:                  # create pods using pod definition in this template
                             # kind of taking a pod.yml here.
    metadata:
      labels:
        app: ngnix-app
    spec:
      containers:
      - name: nginx
        image: ngnix:1.14.2
        ports:
        - containerPort: 80
```

## service

* Logical abstraction for a collection of pods that function exactly alike
* Pods are ephemeral - so service offers a frontend to the pods to other functions
    * Typically services expose a ClusterIP on which they are available. This IP is fixed
      although pods (offering that service) may keep changing with their actual IPs. This
      way other pods contant the service on its ClusterIP instead of bothering with the
      serving pod's ip.
* This is how the service to pod mapping works:
  ```
  service.yml                                      pod.yml
  spec:                                            metadata:
    selector:             -- matched with -->        label:
      project: name-to-match                           project: name-to-match
  ```
  * Note that that is one-to-many mapping. The service forwards the traffic to all
    pods with the matching label.
  * Kubernets keeps track of which pods are available and which pods are gone.

### port-forwarding

* A quick simply way to expose a port to a pod w/o creating a service.

When you run kubectl port-forward svc/orc8r-bootstrapper -n orc8r local:target, kubectl:

1. Resolves the service's selector to find matching pods/alternatively you can directly give your pod in the command
2. Picks one pod (not all of them)
3. Opens a tunnel through the API server → kubelet → that specific pod's target port from your kubectl-client's local port

### Service types

* ClusterIP
    * This is the default. Each service gets an IP at instantiation and has a port by config-definition.
    * Accessible only from within the cluster.
    * Requests coming to the IP and port of the service will be forwarded
     to the IP and target-port of ONE OF THE PODS belonging to the service at that moment.
    * kubectl svc output will show `<svc-port/protocol>`
* NodePort
    * Always also a ClusterIP. In addition gets a node-port (auto-assigned or configured).
    * Exposes a service via a static node-port on every node's IP.
       * When traffic hits any node-ip:node-port, this will forward to the backing pod's target-port
    * kubectl svc output will show `<svc-port>:<node-port>/protocol`
       * The svc-port is not used when traffic hits the node-port path, but it's still the port
        the ClusterIP listens on for intra-cluster traffic
* LoadBalancer
    * Is also a NodePort. The LB listens on the svc-port(s) externally.
    * Exposes the service via the cloud provider's internet-facing load balancer.
       * If your cluster runs on AWS, this Service will automatically provision
        an AWS Network Load Balancer (NLB) or Classic Load Balancer (CLB).
    * When traffic hits the external-lb-hostname on svc-port, it is forwarded to any internal-node:node-port
    * kubectl svc output will show `<svc-port>:<node-port>/protocol` (same format as NodePort)
       * The node-port is embedded in this same service — there's no separate NodePort service
        in the `kubectl get svc` listing. To trace the full chain (svc-port → node-port → target-port
        → pod), you need to inspect this LB service's full YAML output.
* ExternalName
    * Maps a service to a predefined externalName field by returning a value for the CNAME record.

So cluster-ip has one spec.ports[].port, while Nodeport/LB have one extra spec.ports[].nodePort

* For all types, the **selector** in the service definition determines which pods receive traffic.
  Kubernetes matches pod labels against the selector to build the endpoints list.


### Sample service file

```yaml
apiVerson: apps/v1
kind: service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer
  selector:
    app: nginx-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### Explanation of get output


* The CLUSTER-IP value is an IP address on the internal Kubernetes Pod
  network and is used by other Pods and applications running on the
  cluster. You won’t be connecting to that address.
* The Kubernetes service is used internally by Kubernetes for Service discovery.

```sh
NAME                                    TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)                                   AGE
bootstrapper-orc8r-nginx-proxy          LoadBalancer   10.101.99.35     <pending>     80:31638/TCP,443:31479/TCP,8444:32159/TCP 4h15m
db                                      NodePort       10.107.209.211   <none>        5432:31184/TCP,5433:31046/TCP             4h16m
domain-proxy-configuration-controller   ClusterIP      10.108.80.166    <none>        8080/TCP                                  4h15m
kubernetes                              ClusterIP      10.96.0.1        <none>        443/TCP                                   17h
```

## ingress

An Ingress is a Kubernetes resource that manages HTTP/HTTPS routing into the cluster — think of it as a Layer 7 (application-level) reverse proxy sitting in front of
your services.

Instead of giving each service its own LoadBalancer (each costing an AWS NLB), you have one load balancer (the Ingress Controller) that routes based on hostname or
URL path:

                    ┌─ api.example.com ──→ svc/api-service:80
Internet → Ingress ─┤
                    ├─ app.example.com ──→ svc/web-service:80
                    │
                    └─ app.example.com/admin ──→ svc/admin-service:80

An Ingress has two parts:

1. Ingress resource — a YAML config that defines routing rules (host, path → service)
2. Ingress Controller — a pod running nginx/traefik/ALB that reads those rules and does the actual proxying. Without a controller, Ingress resources do nothing.

Compared to what you've seen so far:

┌──────────────────┬───────────┬─────────────────────┬─────────────────────┐
│                  │   Layer   │ One LB per service? │       Routing       │
├──────────────────┼───────────┼─────────────────────┼─────────────────────┤
│ LoadBalancer svc │ L4 (TCP)  │ Yes (expensive)     │ IP + port only      │
├──────────────────┼───────────┼─────────────────────┼─────────────────────┤
│ Ingress          │ L7 (HTTP) │ No — shared         │ Host, path, headers │
└──────────────────┴───────────┴─────────────────────┴─────────────────────┘


## Labels

* Key value pairs
* Eg:
  ```
  "release" : "stable", "release" : "canary"
  ```
* Label selectors
    * Equality
    * Set based - IN, NOTIN, EXISTS

## namespaces

* All objects are placed in `default` namespace at start
* The `kube-system` namespace refers to resources that deal with kubernets control plane

```yaml
apiVersion: v1
kind: Namespace
metadata:
    name: custom-namespace
```

* You then call out the `namespace: name` in the `metadata` of other objects like svc, pod

* namespaces DONT provide any network isolation. If a pod in ns-A knows the ip of a pod in ns-B,
  it can just communiate with it.

## probes

https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes

* Lets us test the health and status of a pod

* readiness probe
* liveliness probe
* called out in the `pod.spec.containers`

## users

* Even though a normal user cannot be added via an API call, any user that
  presents a valid certificate signed by the cluster's certificate authority
  (CA) is considered authenticated.
* Meant to be used by humans

## service account

* Created by doing requests to api server

## roles

Eg: `clusterrole=view`

## rolebinding

* binds a role to a service-account on a namespace


# kubectl commands

## environment

```sh
# this env variable give kubectl information on
# where the cluster runs and the auth details
export KUBECONFIG=/usercode/config
```


## General notes

* apply command
    * takes the yaml file and sends to api server
* get and describe
    * state information about the object
    * get give brief info, describe gives detailed info

## Commands cheat-sheet

* Kubectl own cheatsheet: https://kubernetes.io/docs/reference/kubectl/cheatsheet/

```sh

# version
kubectl version --client

# cluster related
kubectl cluster-info

# node related
kubectl get nodes

## check for taints
kubectl describe node/$node | grep -i taint

# pod related
kubectl get all
kubectl get pods --show-labels
kubectl get pods --selector keyname=value
kubectl get pods -l 'keyname in (value1,value2)'  # notin
kubectl get pods -o wide
kubectl describe pod
kubectl describe pod/pod_name
kubectl label pod/pod_name keyname=value --overwrite
kubectl label pod/pod_name keyname-  # deletes the label keyname
##connecting into a pod
kubectl exec -it pod/pod_name -c container_name_in_pod /bin/bash
kubectl delete pod pod_name
# delete all pods with a label
kubectl delete pod -l label1

# deployment related
kubectl apply -f deployment.yml
kubectl get deployment/helloworld -o yaml | less
kubectl describe deployment/deployment_name
kubectl expose deployment helloworld --type=NodePort
kubectl expose deploy/nexus -n nexus-artifactory --port 5559 --target-port 5559 --type NodePort --name nexus-srs-docker
kubectl delete deployment deployment_name
kubectl rollout history deployment/deployment_name
kubectl rollout undo deployment/deployment_name
kubectl rollout restart deploy deploymentname
#other args
# --to-revision=N       => to that revision as reported in history


# service related
kubectl get service
kubectl describe service
kubectl delete svc service_name

# General creation(?)
kubectl create -f <file.yml>
#other args to create
# --record          => keeps a log of changes.

kubectl logs pod/pod_name
# in case of multi-container pod
kubectl logs pod/pod_name --container container_name
## tail/follow the logs
kubectl logs -f pod/pod_name

# port forward to a pod
kubectl port-forward --address <address> <podname> port1:port2
## --address <>     -- to understand this. I have seen only 0.0.0.0
## podname or svcname
## port1            -- port of the location machine
## port2            -- port of the pod where its offering service
# to a service
kubectl port-forward --address <address> svc/<svcname> port1:port2

## list all port-forwards
kubectl get svc -o json | jq '.items[] | {name:.metadata.name, p:.spec.ports[] } | select( .p.nodePort != null ) | "\(.name): localhost:\(.p.nodePort) -> \(.p.port) -> \(.p.targetPort)"'

### for node port services:
###
#### ports:
#### - nodePort: 32766
####   port: 5557
####   protocol: TCP
####   targetPort: 5557
# * port: (or serviceport) The front-door for the service. The service is availabe on ClusterIP:port. Each service gets a IP in the cluster
# * nodePort: For nodeport type services, the service is also available on this port on all nodes(their ips)
# * targetPort: The port where inside the pod, the application is listening
##
## In a one line listing, you see serviceport:nodeport
## NAMESPACE           NAME               TYPE           CLUSTER-IP      EXTERNAL-IP PORT(S)         AGE
## nexus-artifactory   prov-docker-reg    NodePort       10.233.57.43    <none>      5557:32766/TCP  289d
## monitoring          loki-stack-grafana ClusterIP      10.233.57.83    <none>      80/TCP          274d

## get node-pod distribution .. search: count
kubectl get pods -A -o wide --no-headers | awk '{n[$8]++} END {for (i in n) print n[i], i}' | sort -rn


## explain a spec
kubectl explain pod
kubectl explain pod.spec
## give a good liner of all properties of an object
kubectl explain pod --recursive

## delete entire namespace with all its pods
kubectl delete ns namespace1

```

* On the host running kubectl commands

```sh
# config (that of local kubectl)
kubectl config view

## change the cluster
kubectx <clustername>
kubectx minikube

## or
kubectl config get-contexts
kubectl config use-context minikube

# change something in the config
kubectl config set-context --current --namespace shield

```

* abbreviations

```
ns   namespace
po   pods
svc  services
rc   replica controller

```



# AWS and kubectl

* Install aws-cli : https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions

```
temp_dir=$(mktemp -d /tmp/install-aws-XXXX)
echo "temp_dir is $temp_dir"
curr_dir=$(pwd)
cd $temp_dir
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

#This should now work
aws --version

cd $curr_dir
rm -rf $temp_dir
```

* aws configure : https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html
* setting up aws to a cloudinstance (step-2): https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html

# Minikube

minikube is a lightweight Kubernetes implementation that creates a VM/docker on
your local machine and deploys a simple cluster containing only one node.

* In the default installation, minikube starts a docker that then runs all containers within it.


* Link to instal kubernets/minibox within a vm
  https://webme.ie/how-to-run-minikube-on-a-virtualbox-vm/


```sh
minikube start

minikube service list
minikube service servicename

#destroy everthing
minikube delete --all

#get into the minikube
minikube ssh
```

# General notes

## Cloud-native application

A cloud-native application must :
* Scale on demand
* Self-heal
* Support zero-downtime rolling updates
* Run anywhere that has Kubernetes

## microservices

REST - REpresentational State Transfer

* each service can be written in a language that is most appropriate for it
* each service can be independantly replaced as long as the api change only
  in a backwards compatible way
* can scale independantly

