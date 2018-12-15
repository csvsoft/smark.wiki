## Docker Concepts
### Docker file
Dockerfile defines what goes on in the environment inside your container.
 Networking interfaces and disk drives is virtualized inside this environment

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