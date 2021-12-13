## Cluster Architecture

### The Control Plane

_kube-apiserver_

This is the frontend server for the control plane, handling API requests.

_etcd_

This is the database where Kubernetes stores all its information: what
nodes exist, what resources exist on the cluster, and so on.

_kube-scheduler_

This decides where to run newly created Pods.

_kube-controller-manager_

This is responsible for running resource controllers, such as
Deployments.

_cloud-controller-manager_

This interacts with the cloud provider (in cloud-based clusters),
managing resources such as load balancers and disk volumes.

### Node Components

Cluster members that run user workloads are called worker nodes.

Each worker node in a Kubernetes cluster runs these components:

_kubelet_

This is responsible for driving the container runtime to start workloads
that are scheduled on the node, and monitoring their status.

_kube-proxy_

This does the networking magic that routes requests between Pods on
different nodes, and between Pods and the internet.
Container runtime

This actually starts and stops containers and handles their
communications. Historically the most popular option has been Docker,
but Kubernetes supports other container runtimes as well, such as
containerd, and CRI-O

