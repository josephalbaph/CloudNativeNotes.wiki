# Cloud Native With Kubernetes
# Chapter 2. First Steps with Kubernetes
```
docker version
```
```
sudo docker version
sudo usermod -aG docker $USER && newgrp docker
docker container run -p 9999:8888 --name hello cloudnatived/demo:hello
http://localhost:9999/

git version
git clone https://github.com/cloudnativedevops/demo.git
```
### Looking at the Source Code
```
cd demo/hello
ls
```

Dockerfile README.md go.mod main.go

**main.go**

```
package main

import (
 "fmt"
 "log"
 "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
 fmt.Fprintln(w, "Hello, 世界")
}

func main() {
 http.HandleFunc("/", handler)
 log.Fatal(http.ListenAndServe(":8888", nil))
}
```

### Building a Container
**Dockerfile**
```
FROM golang:1.17-alpine AS build
WORKDIR /src/
COPY main.go go.* /src/
RUN CGO_ENABLED=0 go build -o /bin/demo

FROM scratch
COPY --from=build /bin/demo /bin/demo
ENTRYPOINT ["/bin/demo"]
```

### Running docker image build

`docker image build -t myhello .`

### Naming Your Images.

`docker container run -p 9999:8888 myhello`

### Port Forwarding

`docker container run -p HOST_PORT:CONTAINER_PORT ...`

## Container Registries
### Authenticating to the Registry
```
docker login
```
```
Login with your Docker ID to push and pull images from Docker
Hub. If you don't
have a Docker ID, head over to https://hub.docker.com to create
one.
Username: YOUR_DOCKER_ID
Password: YOUR_DOCKER_PASSWORD
Login Succeeded
```
### Naming and Pushing Your Image
```
docker image tag myhello YOUR_DOCKER_ID/myhello
```
```
docker image push YOUR_DOCKER_ID/myhello
```
```
The push refers to repository [docker.io/YOUR_DOCKER_ID/myhello]
b2c591f16c33: Pushed
latest: digest:
sha256:7ac57776e2df70d62d7285124fbff039c9152d1bdfb36c75b5933057ce
fe4fc7
size: 528
```
### Running Your Image
```
docker container run -p 9999:8888 YOUR_DOCKER_ID/myhello
```
## Hello, Kubernetes
### Running the Demo App
```
kubectl run demo --image=YOUR_DOCKER_ID/myhello --port=9999 --labels app=demo
```
```
pod/demo created
```
```
kubectl port-forward pod/demo 9999:8888
```
```
Forwarding from 127.0.0.1:9999 -> 8888
Forwarding from [::1]:9999 -> 8888
```
```
http://localhost:9999/ 
```
```
kubectl get pods --selector app=demo
```
### If the Container Doesn’t Start
```
kubectl delete pod demo
```


