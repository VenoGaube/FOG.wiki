## IPFS Microservice
Microservice will be used to add publications to the [IPFS](https://ipfs.io/) network and to retrieve them. Backend REST API will be developed in Golang with a web framework called Gin. We will be running an IPFS node with an [official docker image](https://hub.docker.com/r/ipfs/go-ipfs/) inside of a container.

### Objectives & Tasks
- Run IPFS node in a docker container on a public or private IPFS network. It will be used as a decentralized file storage.
- Develop a REST API microservice which will be able to communicate with IPFS node and will expose endpoints for other microservices to use.
- Using docker compose and bash scripts make it easier for others to get the IPFS node and corresponding microservice up and running.