To install docker, you have to

Enable BIOS virtualization on your machine.
Install Docker-Toolbox..exe (1.12.2 recommended)
To build in the docker controlled environment,

Go to this directory /d/workspace/digitalbanking-microservice/digitalbanking-accountsservice
Run this command to create the image
mvn package docker:build
To see the list of images, use
docker images
Use this command to run the image:
cd /src/main/docker docker-compose up