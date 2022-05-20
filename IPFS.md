## IPFS
The InterPlanetary File System is a protocol and peer-to-peer network for storing and sharing data in a distributed file system. IPFS uses content-addressing to uniquely identify each file in a global namespace connecting all computing devices.

IPFS nodes must be bootstrapped to find peers, meaning they must have ip address of other nodes inside their configuration to be able to connect to entire network. Content can be addressed with unique identifiers that are written as a string `QmcfFS2MFVJRvn6ZLKPSDga69BxipAyo3hnmRHjjPfVjkU`. IPFS node checks if any of its peers have content with given ID and downloads it.

#### Setup IPFS node locally
1. [Download](https://hub.docker.com/r/ipfs/go-ipfs/) official docker image.
2. Run image using this [tutorial ](https://docs.ipfs.io/how-to/run-ipfs-inside-docker/#set-up) as guideline.
3. Check if you have any peers in swarm with command `ipfs swarm peers`. Node needs to be connected to at least two other nodes in order to expose [HTTP RPC API](https://docs.ipfs.io/reference/http/api/#getting-started) which allows you to communicate with IPFS programmatically.
4. Upload a file with `ipfs add -r export/some_file.txt` or using RPC API `curl -X POST -F file=/path_to/some_file.txt "http://127.0.0.1:5001/api/v0/add"`.
5. See contents of a file with `ipfs cat QmcfFS2MFVJRvn6ZLKPSDga69BxipAyo3hnmRHjjPfVjkU` or using RPC API `curl -X POST "http://127.0.0.1:5001/api/v0/cat?arg=QmcfFS2MFVJRvn6ZLKPSDga69BxipAyo3hnmRHjjPfVjkU`.

#### Configuration
Configuration file of IPFS node can be seen using `ipfs config show` command which prints out config file in its entirety. To see specific field you can write `ipfs config Addresses.API`. To change a field you type `ipfs config Addresses.API 172.0.0.1:8080`.
```bash
> ipfs config Addresses.API
127.0.0.1:5001
```

## IPFS Microservice
Microservice will be used to add publications to the [IPFS](https://ipfs.io/) network and to retrieve them. Backend REST API will be developed in Golang with a web framework called Gin. We will be running an IPFS node with an [official docker image](https://hub.docker.com/r/ipfs/go-ipfs/) inside of a container.

## Objectives & Tasks
- Run IPFS node in a docker container on a public or private IPFS network. It will be used as a decentralized file storage.
- Develop a REST API microservice which will be able to communicate with IPFS node and will expose endpoints for other microservices to use.
- Using docker compose and bash scripts make it easier for others to get the IPFS node and corresponding microservice up and running.