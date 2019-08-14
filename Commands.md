### Docker Details
* docker -v or docker version --> version of docker
* docker info --> More details about the server.
* docker --help or docker contianer --help

### Docker List Container/Images
* docker ps or docker container ls --> Lists all the containers 
* docker ps -a or docker container ls -a 
* docker images --> List all the images.
* docker image ls --> lists all the images we have.

### Docker Start/Stop/Remove
* docker container start {image name} --> start an existing stopped container.
* docker container rm {list of container ids} --> remove a docker container, note you cannot remove a running container.
* docker container rm -f <list of container ids> --> removes all docker containers in the list by force.
* docker stop {containerid} or docker container stop {containerid} --> stop a particular docker container.

### Docker Run
* docker container run --> always starts a new container.
* docker container run --publish 80:80 nginx --> run nginx on the machine.
* docker container run --publish 80:80 --detach nginx --> runs the nginx server in the background.
* docker container run --publish 80:80 --detach --name <name of the container> nginx --> specify the name of the container.

### Dokcer Logs
* docker container logs {name of the container} or {containerid} --> shows log of a container running in the background.
* docker container logs -f {name of the container} or {containerid} --> shows log of a container running in the background.
* docker container logs --tail 20 webhost
* docker container logs --tail all webhost

### Docker Container Management
* docker container top {name of the container} or {containerid}  --> Display the running processes of a container
* docker container inspect {name of the container} or {containerid} 
* docker container stop {name of the container} or {containerid} 
* docker container stats {name of the container} or {containerid} 
* docker container port {name of the container} or {containerid} 
* docker network ls
* docker network inspect {netwrok name}
* docker network create my_app_net
* docker container run -d  --name {name of container} --network {name of network} {image name}