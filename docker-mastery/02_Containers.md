## 02 Creating and Using Containers Like a Boss

- Docker configuration values
  ```bash
  docker version
  docker info
  ```
- Running a Container
  ```bash
  docker run --publish 80:80 nginx #old way
  docker container run --publish 80:80 --detach nginx
  docker container run --publish 80:80 --detach --name=webhost nginx
  docker logs webhost #old way
  docker container logs webhost
  docker ps #old way
  docker container ls -a
  docker stop <CID> #old way 
  docker rm #old way
  docker container rm -f #delete a running container
  docker run --name mongo -d mongo #old way
  ```
