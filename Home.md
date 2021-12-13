# Cloud Native With Kubernetes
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


