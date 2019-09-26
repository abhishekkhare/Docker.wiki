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
* docker container start -ai {image name} --> start an existing stopped container in interactive mode.
* docker container rm {list of container ids} --> remove a docker container, note you cannot remove a running container.
* docker container rm -f <list of container ids> --> removes all docker containers in the list by force.
* docker stop {containerid} or docker container stop {containerid} --> stop a particular docker container.
* docker container stop {list of name of the container} or {list of containerid} 

### Docker Run
* docker container run --> always starts a new container.
* docker container run --publish 80:80 nginx --> run nginx on the machine.
* docker container run --publish 80:80 --detach nginx --> runs the nginx server in the background.
* docker container run --publish 80:80 --detach --name <name of the container> nginx --> specify the name of the container.
* docker container run -it --name {container name} {image name} {command or args for image} --> docker run interactively 
* docker container run -d  --name {name of container} --network {name of network} {image name}
* docker container run --rm -it <image name>:<version> <command> --> -rm would remove the container once the command is exited.
* docker container run -d --name {continer name} -v {volume name}:{volume location} {image name}
* docker container run -d --name nginx -p 80:80 -v $(pwd):/usr/share/nginx/html nginx --> binding directory between host and container.




### Docker Exec
* docker container exec -it {name of the container} or {containerid} {command}


### Dokcer Logs
* docker container logs {name of the container} or {containerid} --> shows log of a container running in the background.
* docker container logs -f {name of the container} or {containerid} --> shows log of a container running in the background.
* docker container logs --tail 20 webhost
* docker container logs --tail all webhost

### Docker Image Management
* docker container pull {image name} --> pulls the latest image from the docker hub.
* docker pull {image name}:{tag name}
* docker image tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG] --> Create a new new image 
* docker image push {image name}:{tag name}
* docker image tag {image name} {image name}:{tag name} --> adding tag to an image
* docker image ls
* docker image build -t {image name} {directory to build the image}
* docker image rm {image name}:{tag name}
* docker image prune --> careful this removes images, look for more details before using.
* docker image prune --> to clean up just "dangling" images
* docker system prune --> will clean up everything
* docker image prune -a  --> which will remove all images you're not using
* docker image inspect --> see image details
* docker system df --> to see space usage.

### Docker Container Management
* docker container top {name of the container} or {containerid}  --> Display the running processes of a container
* docker container inspect {name of the container} or {containerid} --> Display metadata about how the container was started.
* docker container stats --> displays live performance of all the containers.
* docker container stats {name of the container} or {containerid} --> displays live performance of a containers.

### Docker Network
* docker container port {name of the container} or {containerid} 
* docker container inspect --format '{{ .NetworkSettings.IPAddress }}' {name of the container} or {containerid} --> displays the ip address of the container.
* docker network ls
* docker network inspect {netwrok name}
* docker network create {network name}
* docker network connect {network_id} {containerid}
* docker network disconnect {network_id} {containerid}

### Docker Volume 
* docker volume ls
* docker volume prune
* docker volume create


