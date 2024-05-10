Instruction for after pulling the main repo.

A) For PHP:
    i) Go the php folder using terminal and run command for build docker image.
        command : docker build -t <imageName> .

    ii) Use below command for run container and see output from index.php in containers log.
        command : docker container run -d -it <imageName>

    iii) Below command for container continuously running so developer modify php file. Following command mount the local directory to the container directory.
        command : docker run -d -it -v ${PWD}:/usr/run/php <imageName> tail -f


B) For PYTHON:
    i) Go the python folder using terminal and run command for build docker image.
        command : docker buildx build --platform=linux/amd64 -t <imageName> .

    ii) Use below command for run container and see output from index.py in containers log.
        command : docker container run -d -it <imageName>

    iii) Below command for container continuously running so developer modify php file. Following command mount the local directory to the container directory.
        command : docker run -d -it -v ${PWD}:/usr/run/py <imageName> tail -f