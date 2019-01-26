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
  - Each virtual network route s through NAT firewall on host IP
  - All container on a virtual network can talk to each other without -p
  - Best practice is to create a new virtual network for each app:
    - network "my_web_app" for mysql and php/apache container
    - network "my_api" for mongo and nodejs containers
  - Make new virtual networks
  - Attach containers to more then one virtual network (or none)
  - Skip virtual network and use host IP (--net=host) 
  - Use different Docker network drivers to gain new abilities
  ```bash
  docker run -p 80:80 -d --name web nginx
  docker port web # open ports
  docker inspect --format '{{.NetworkSettings.IPAddress}}' web #ip
  ```

- Docker Networks: CLI Management
  ```bash
  docker network ls                 # Show networks
  docker network inspect            # Inspect a network
  docker network create --driver    # Create a network
  docker network network connect    # Attach a network to container
  docker network network disconnect # Detach a network from container
  # Examples
  docker network create test_net                    # Create a n/w
  docker network ls                                 # list all n/w
  docker container run -d --network test_net nginx  
  docker ps
  docker network inspect test_net                   # check containers in n/w
  docker container inspect gifted_khayyam           # check n/w for container
  docker network connect bridge gifted_khayyam      # connect to new n/w
  docker container inspect gifted_khayyam            
  docker network disconnect test_net gifted_khayyam # Disconnect from old n/w
  docker container inspect gifted_khayyam 
  ```

- Docker Networks: DNS
  - When you create a network in docker it automatically creates a DNS Server
  - DNS is not available on default network 'bridge'
  ```bash
  # Create a network with default bridge driver (-d)
  docker network create mynet
  # Create two alpine containers with detached interactive tty.
  docker run -dit --net mynet --name c1 alpine
  docker run -dit --net mynet --name c2 alpine
  # ping using dns name 
  docker exec -it c1 ping c2
  docker exec -it c2 ping c1
  ```

- Assignment: CLI App Testing
  - Check default `curl --version` on `ubuntu:14.04` and `centos:7`
  ```bash
  # Running a Ubuntu container 
  docker run -it --rm ubuntu:14.04
    apt update && apt install curl -y
    curl --version    # curl 7.53.0
    exit
  # Running a Centos 7 container
  docker run -it --rm centos:7
    yum update curl
    curl --version   # curl 7.29.0
    exit
  # Using (--rm) remover containers automatically on exit
  ```

- Assignment: DNS Round Robin Test
  - Create your own docker network and run containers with `--net-alias`
  ```bash
  # Create a network (default bridge driver) 
  docker network create dnsrr
  # launch 2 containers of elasticsearch:2 with --net-alias search
  docker run -d --net dnsrr --net-alias search elasticsearch:2 
  docker run -d --net dnsrr --net-alias search elasticsearch:2
  # inspect running instance for alias
  docker inspect --format \
    "{{.Name}} {{range .NetworkSettings.Networks}}{{.Aliases}}{{end}}" \
    $(docker ps -aq)
  # Check DNS name resolution
  docker run --rm --net dnsrr alpine nslookup search
  # Check which server request is hitting.
  docker run --rm --net dnsrr centos:7 curl -s search:9200
  ```