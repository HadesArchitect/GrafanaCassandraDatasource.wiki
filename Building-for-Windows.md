Building project on Windows:

```
docker run --rm -v %cd%:/opt/gcds -w /opt/gcds node:16-alpine yarn install
docker run --rm -v %cd%:/opt/gcds -w /opt/gcds node:16-alpine yarn build
docker run --rm -v %cd%:/go/src/github.com/ha/gcp -w /go/src/github.com/ha/gcp/backend golang:1-alpine go mod vendor
docker run --rm -v %cd%:/go/src/github.com/ha/gcp -w /go/src/github.com/ha/gcp/backend golang:1-alpine go build -o ../dist/cassandra-plugin_linux_amd64 .
```