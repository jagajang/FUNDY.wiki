## Develop Info
### Participants

|participants|
|-|
|최재원(Leader)|
|고성빈|
|권기윤|
|김혁준|
|문상영|
|이윤수|

### Period

6 Sep, 2022 ~ Present

### Background

The component requires some other servers including DB server. It is inconvenient to set servers whenever test is executed on local. Also it is important to uniform develop environment to prevent unexpected bugs which appear only in certain conditions.


## Development

### Kubernetes
#### yaml
Configuration files should be prepared. Creation and destruction script for cluster are also needed.
#### Intellij integration
Integrate Intellij so that developers can easily deploy the code. Have to check whether the cluster and each server(pod) exist. Initialize each server only if they are not being executed. Note that if the core server is running, this server should be replaced.
#### Wiki
Documentation on how to run Kubernetes and how to add servers in the cluster are required.

### Servers
#### Core Server
The main server. (This repository)
#### DB server
DB server must have static IP or domain name in order to be accessed by the main server.

## Issues
- [Set k8s on local env.](https://github.com/jagajang/FUNDY/issues/11)

## Reference

- [Kubernetes](https://kubernetes.io/ko/)