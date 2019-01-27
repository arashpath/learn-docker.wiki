## Container Images_ Where To Find Them and How To Build Them
> An Image is an ordered collection of root filesystem changes and the corresponding execution parameters for use within a container runtime.

Not Complete OS. No kernel, kernel modules (e.g. drivers)

- Docker Hub
  - https://hub.docker.com/search?q=&type=image

- Images
  >besides the `IMAGE ID` docker images can be referred using 
  `<user>/<repo>:<tag>` default tag is latest

  >Official repositories get root name space of registry so they don't have
  user name or company name    
  ```bash
  # list pulled images
  docker image ls 
  docker images
  docker history nginx:latest         # Changes in the image
  docker inspect nginx                # JSON metadata about image
  ```
- Images tagging
  ```bash
  docker image tag                    # used to tag a image
  docker tag nginx:latest fssai/nginx # tagging a created image
  docker image push fssai/nginx       # uploading image to docker hub
  docker login                        # must login before uploading
  docker logout                       # must logout as login will be stored permanently
  ```
- Image building 
  - 