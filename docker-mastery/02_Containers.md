## 02 Creating and Using Containers Like a Boss

- Docker configuration values
  ```bash
  docker version
  docker info
  ```
- Running a Container
  ```bash
  docker run --publish 80:80 nginx  # old way
  docker container run --publish 80:80 --detach nginx
  docker container run --publish 80:80 --detach --name=webhost nginx
  docker logs webhost               # old way
  docker container logs webhost
  docker ps                         # old way
  docker container ls -a
  docker stop <CID>                 # old way 
  docker rm                         # old way
  docker container rm -f            # delete a running container
  docker run --name mongo -d mongo  # old way
  docker top mongo
  ```
- Running multiple containers
  ```bash
  # using --detach (or -d) and --env (or -e) for environmental variables
  docker container run -d --name proxy  -p 80:80     nginx
  docker container run -d --name websrv -p 8080:80   httpd 
  docker container run -d --name db     -p 3306:3306 \
                  -e MYSQL_RANDOM_ROOT_PASSWORD=yes  mysql  
  docker container logs mysql -f # checking logs for root password 
  docker container ls
  docker container stop nginx apache mysql 
  docker container rm   nginx apache mysql 
  docker container ls -a   
  ``` 
- Process Monitoring CLI
  ```bash
  docker container run --name web -d -p 80:80 nginx
  docker container top      # docker top
  docker container inspect  # docker inspect
  docker container stats    # docker stats
  ```
- Shell Inside containers
  ```bash
  # (-t) pseudo-TTY and (-i) interactive keeps terminal open
  docker container run -it        # start new container interactively 
  docker container run exec -it   # run additional cmd in existing container
  docker run -it nginx bash       # run in a interactive mode with bash
  docker run -it --name os ubuntu # no need to specify bash
  docker ps -a                    # container stops on exit
  docker container start -ia os   # start container again in interactive mode
  docker exec -it db bash         # shell inside already started container
  docker run -it alpine sh        # alpine dose not have bash
  ```
- Docker Network: Concepts
  - Each container connected to a private virtual network "bridge"
  - Each virtual network routs through NAT firewall on host IP
  - All container on a virtual network can talk to each other without -p
  - Best practice is to create a new virtual network for each app:
    - network "my_web_app" for mysql and php/apache container
    - network "my_api" for mongo and nodejs containers

  ```bash
  docker run -p 80:80 -d --name web nginx
  docker port web # open ports
  docker inspect --format '{{.NetworkSettings.IPAddress}}' web #ip