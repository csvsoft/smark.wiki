## Docker Concepts
### Docker file
Dockerfile defines what goes on in the environment inside your container, it is the shopping list to build an docker image
 Networking interfaces and disk drives is virtualized inside this environment
```shell
docker build -t <name> <pathToDockerfile>
```

### Docker image
Docker image is an inert, immutable file , built from docker build command.Normally stored in a docker registry.

List local images
```shell
docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
hellofriend         latest              2eee2b30eaef        About an hour ago   131MB
hello-world         latest              4ab4c602aa5e        3 months ago        1.84kB
```
* REPOSITORY column comes from the -t flag of the docker build
* TAG The full tag is: [REGISTRYHOST/][USERNAME/]NAME[:TAG], "latest" is used if no tag is specified.
* IMAGE ID the first 12 characters of the full imageID.

Tag and share images
```shell
docker tag <image> username/repository:tag  # Tag <image> for upload to registry
docker push username/repository:tag            # Upload tagged image to registry
docker run username/repository:tag                   # Run image from a registry
```

## Docker Container
Docker container is the instances of docker images, run a image will produce a container

Run an docker image
```shell
docker run -d -p <hostPort>:<docker port> <imageName>
      --rm   #Automatically remove the container when it exits

```
Container commands 
```shell
docker container ls -a                 # List all containers
docker container stop <hash>           # Gracefully stop the specified container
docker container kill <hash>           # Force shutdown of the specified container
docker container rm <hash>             # Remove specified container from this machine
```
### Volume
There are two ways to manage the docker persistency, volume is recommended approach to manage the data.
Volumes are stored in a part of the host filesystem which is managed by Docker (/var/lib/docker/volumes/)

```shell
docker volume create <volName>       #Create a volume with name <volName>
docker volume inspect <volName>      #Check volume metadata
docker volume rm <volName>           #rm volumne
docker run -d --name <containerName> --mount source=<volName>,target=<containerPath> ngnix:latest [readonly] #Start a container with volume
docker inspect <containerName>       #Verify the volume mounted correctly
```



In Dockerland, there are images and there are containers. The two are closely related, but distinct. 



1. Run docker command without sudo prefix
```shell
sudo groupadd docker
sudo usermod -aG docker $USER
```
After relogin, user should be able run docker commands directly.

2. Frequently Used Commands:
```shell
# List images
docker image ls
# List all containers
docker container ls --all
```
3. Docker File Storage

By default, all docker files are stored in the directory: /var/lib/docker, an easy way to change it is to create a symbolic link to let it point to another directory.
```shell
sudo cp -r /var/lib/docker <target_dir>
sudo rm -rf /var/lib/docker
ln -s /var/lib/docker <target_dir>

```