1. Run docker command without sudo prefix
```shell
sudo groupadd docker
sudo usermod -aG docker $USER
```
After relogin, user should be able run docker commands directly.

2. Frequently Used docker commands:
```shell
# List images
docker image ls
# List all containers
docker container ls --all
```