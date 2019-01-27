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
  docker build --tag=friendlyhello .    # built container
  docker image ls                       # list images
  docker run -p 4000:80 friendlyhello   # running containers
  docker run -d -p 4000:80 friendlyhello
  curl http://localhost:4000            # Check website
  docker container ls                   # list running containers
  docker container stop $CONTAINER_ID   # stop using container id 
  docker login                          # login to docker
  # tag the created image <user>/<repository>:<version>
  docker tag friendlyhello fssai/get-started:part2
  docker push fssai/get-started:part2   # push image to docker hub
  docker run -p 4000:80 fssai/get-started:part2
  ```

### 3: Services