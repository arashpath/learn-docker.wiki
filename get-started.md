## Get Started With Docker
   https://docs.docker.com/get-started

### 1: Orientation
```bash
## List Docker CLI commands
docker
docker container --help

## Display Docker version and info
docker --version
docker version
docker info

## Execute Docker image
docker run hello-world

## List Docker images
docker image ls

## List Docker containers (running, all, all in quiet mode)
docker container ls
docker container ls --all
docker container ls -aq
```

### 2: Containers
- Create a empty directory `mkdir testapp && cd testapp` with `Dockerfile`
  >Dockerfile
  ```dockerfile
  # Use an official Python runtime as a parent image
  FROM python:2.7-slim
  
  # Set the working directory to /app
  WORKDIR /app
  
  # Copy the current directory contents into the container at /app
  COPY . /app
  
  # Install any needed packages specified in requirements.txt
  RUN pip install --trusted-host pypi.python.org -r requirements.txt
  
  # Make port 80 available to the world outside this container
  EXPOSE 80
  
  # Define environment variable
  ENV NAME World
  
  # Run app.py when the container launches
  CMD ["python", "app.py"]
  ```
- Two more files `requirement.txt` and `app.py`
  >requirement.txt
  ```
  Flask
  Redis
  ```
  >app.py
  ```python
  from flask import Flask
  from redis import Redis, RedisError
  import os
  import socket
  
  # Connect to Redis
  redis = Redis(host="redis", db=0, socket_connect_timeout=2, socket_timeout=2)
  
  app = Flask(__name__)
  
  @app.route("/")
  def hello():
      try:
          visits = redis.incr("counter")
      except RedisError:
          visits = "<i>cannot connect to Redis, counter disabled</i>"
  
      html = "<h3>Hello {name}!</h3>" \
             "<b>Hostname:</b> {hostname}<br/>" \
             "<b>Visits:</b> {visits}"
      return html.format(name=os.getenv("NAME", "world"), hostname=socket.gethostname(),   visits=visits)
  
  if __name__ == "__main__":
      app.run(host='0.0.0.0', port=80)
  ```
- Building the container and run it
  ```bash
  docker build -t friendlyhello . # Create image using this directory's Dockerfile
  docker run -p 4000:80 friendlyhello # Run "friendlyname" mapping port 4000 to 80
  docker run -d -p 4000:80 friendlyhello        # Same thing, but in detached mode
  docker container ls                                # List all running containers
  docker container ls -a             # List all containers, even those not running
  docker container stop <hash>           # Gracefully stop the specified container
  docker container kill <hash>         # Force shutdown of the specified container
  docker container rm <hash>        # Remove specified container from this machine
  docker container rm $(docker container ls -a -q)         # Remove all containers
  docker image ls -a                             # List all images on this machine
  docker image rm <image id>            # Remove specified image from this machine
  docker image rm $(docker image ls -a -q)   # Remove all images from this machine
  docker login             # Log in this CLI session using your Docker credentials
  docker tag friendlyhello fssai/get-started:part2        # Tag <image> for upload
  docker push fssai/get-started:part2            # Upload tagged image to registry
  docker run fssai/get-started:part2                   # Run image from a registry
  ```

### 3: Services
- Docker Compose
  >A `docker-compose.yml` file is a YAML file that defines how Docker containers should behave   in production.
  ```docker
  version: "3"
  services:
    web:
      image: fssai/get-started:part2                # our image username/repo:tag
      deploy:
        replicas: 5                                             # run 5 instances
        resources:
          limits:
            cpus: "0.1"            # limit each one ro 10% CPU (across all cores)
            memory: 50M                                         # and 50MB of RAM
        restart_policy:
          condition: on-failure      # immediately restart container if one fails
      ports:
        - "4000:80"                  # map port 4000 of host to 80 of service web
      networks:    # instruct web containers to share port 80 via a load-balanced
        - webnet  # network called webnet. (internally, the containers themselves   
  networks:                       # publish to web port 80 at an ephemeral port.)    
    webnet:         # default settings (which is a load-balanced overlay network)
  ```
- Docker Swarm: running service in scale mode
  ```bash
  docker swarm init                  # initialize a swarm
                 # deploy our getstartedlab service stack
  docker stack deploy -c docker-compose.yml getstartedlab 
  docker service ls               # list running services
  docker service ps getstartedlab    # containers running
  docker stack rm getstartedlab      # removing the stack
  docker swarm leave --force            # take down swarm
  ```

- Docker stack cheat sheet
  ```bash
  docker stack ls                                            # List stacks or apps
  docker stack deploy -c <composefile> <appname>  # Run the specified Compose file
  docker service ls                 # List running services associated with an app
  docker service ps <service>                  # List tasks associated with an app
  docker inspect <task or container>                   # Inspect task or container
  docker container ls -q                                      # List container IDs
  docker stack rm <appname>                             # Tear down an application
  docker swarm leave --force      # Take down a single node swarm from the manager
  ```
