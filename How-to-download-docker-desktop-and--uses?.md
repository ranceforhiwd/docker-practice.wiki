**Get and install application from URL** : [docker-desktop](https://www.docker.com/products/docker-desktop/)

**Dockerfile :**
- To build the image, you'll need to use a Dockerfile. 
- A Dockerfile is simply a text-based file with no file extension that contains a script of instructions. Docker uses this script to build a container image.

**Build docker image using docker file** : The docker build command builds Docker images from a Dockerfile and a "context". A build's context is the set of files located in the specified PATH or URL.
- Following is the simple command for build docker image.
**docker build -t <imageName> .**

**Run container using docker image** : The docker run command runs a command in a new container, pulling the image if needed and starting the container.
- We need to use following command for run container.
**docker container run -d -it <imageName>**

**References:**
1. https://www.docker.com/products/docker-desktop/
2. https://hub.docker.com/_/nginx
3. https://hub.docker.com/r/trafex/php-nginx/
4. https://docs.docker.com/desktop/

