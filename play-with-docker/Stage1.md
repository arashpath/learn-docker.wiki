# Docker

## Installing Docker on Linux Mint
1. `sudo apt-get remove docker docker-engine docker.io containerd runc`
2. `sudo apt-get update`
3. `sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`
4. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
5. `sudo apt-key fingerprint 0EBFCD88`
6. `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(. /etc/os-release; echo "$UBUNTU_CODENAME") stable"`
7. `sudo apt-get update`
8. `sudo apt-get install docker-ce`

## First Alpine Linux Containers
- Testing Docker: `docker container run hello-world`
- Running your first container
  ```
  docker image pull alpine
  docker image ls
  docker container run alpine ls -l
  docker container run alpine echo "hello from alpine"
  docker container run alpine /bin/sh
  docker container run -it alpine /bin/sh
    echo "Test "
  docker container ls
  docker container ls -a
  ```