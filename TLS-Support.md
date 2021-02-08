To support TLS connections to Cassandra/DSE, the datasource must be built with TLS support enabled. To add it to the plugin, please follow these steps.

 ## Building the backend with TLS support

1) `go get -u github.com/go-bindata/go-bindata/...` - downloading the bindata package
2) Place your tls certificate and tls key into `./backend/creds` folder
3) `cd ./backend && go-bindata -o assets.go ./creds && cd ..` - move credentials files as a `.go` files
4) `go build -i -ldflags "-X main.EnableTLS=true -X main.CertPath=/creds/cert_file_name -X main.KeyPath=/creds/key_file_name -X main.InsecureSkipVerify=true" -o ./dist/cassandra-plugin_linux_amd64 ./backend` - build binary with required variables filled in. 
   If you'd like to use rootCA, do `go build -i -ldflags "-X main.EnableTLS=true -X main.RootCA=/creds/root_ca_file_name" -o ./dist/cassandra-plugin_linux_amd64 ./backend`