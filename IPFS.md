## IPFS
The InterPlanetary File System is a protocol and peer-to-peer network for storing and sharing data in a distributed file system. IPFS uses content-addressing to uniquely identify each file in a global namespace connecting all computing devices.

IPFS nodes must be bootstrapped to find peers, meaning they must have ip address of other nodes inside their configuration to be able to connect to entire network. Content can be addressed with unique identifiers that are written as a string `QmcfFS2MFVJRvn6ZLKPSDga69BxipAyo3hnmRHjjPfVjkU`. IPFS node checks if any of its peers have content with given ID and downloads it.

## IPFS Microservice
Microservice will be used to add publications to the [IPFS](https://ipfs.io/) network and to retrieve them. Backend REST API will be developed in Golang with a web framework called Gin. We will be running an IPFS node with an [official docker image](https://hub.docker.com/r/ipfs/go-ipfs/) inside of a container.

## Objectives & Tasks
- Run IPFS node in a docker container on a public or private IPFS network. It will be used as a decentralized file storage.
- Develop a REST API microservice which will be able to communicate with IPFS node and will expose endpoints for other microservices to use.
- Using docker compose and bash scripts make it easier for others to get the IPFS node and corresponding microservice up and running.