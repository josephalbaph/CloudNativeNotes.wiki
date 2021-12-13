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

### Control plane failure
### Worker node failure
### Trust, but verify

## The Costs of Self-Hosting Kubernetes

### It’s More Work Than You Think

**Is the control plane highly available? **

if any node goes down or becomes unresponsive, 
- does your cluster still work? 
- Can you still deploy or update apps? 
- Will your running applications still be fault-tolerant without the control plane? (See “High Availability”.)

**Is your pool of worker nodes highly available? **
That is, if an outage
should take down several worker nodes, or even a whole cloud
availability zone, will your workloads stop running? Will your
cluster keep working? Will it be able to automatically provision
new nodes to heal itself, or will it require manual intervention?
Is your cluster set up securely? Do its internal components
communicate using TLS encryption and trusted certificates? Do
users and applications have minimal rights and permissions for
cluster operations? Are container security defaults set properly? Do
nodes have unnecessary access to control plane components? Is
access to the underlying etcd database properly controlled and
authenticated?
Are all services in your cluster secure? If they’re accessible from
the internet, are they properly authenticated and authorized? Is
access to the cluster API strictly limited?
Is your cluster conformant? Does it meet the standards for
Kubernetes clusters defined by the Cloud Native Computing
Foundation? (See “Conformance Checking” for details.)
Are your cluster nodes fully config-managed, rather than being set
up by imperative shell scripts and then left alone? The operating
system and kernel on each node needs to be updated, have security
patches applied, and so on.
Is the data in your cluster properly backed up, including any
persistent storage? What is your restore process? How often do you
test restores?
Once you have a working cluster, how do you maintain it over
time? How do you provision new nodes? Roll out config changes
to existing nodes? Roll out Kubernetes updates? Scale in response
to demand? Enforce policies?


