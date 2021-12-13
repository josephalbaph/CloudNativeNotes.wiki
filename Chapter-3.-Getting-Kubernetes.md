## Cluster Architecture

### The Control Plane

_kube-apiserver_

This is the frontend server for the control plane, handling API requests.

_etcd_

This is the database where Kubernetes stores all its information: what
nodes exist, what resources exist on the cluster, and so on.

_kube-scheduler_

