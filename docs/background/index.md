# JSON Knowledge Graph (JKG) 
# Background Information for Deployment

# Docker applications

A _[Docker]((https://www.docker.com))_ application_ consists of two components:
* a _Docker image_ 
* a _Docker container_

## Docker Desktop
_[Docker Desktop](https://docs.docker.com/desktop/)_ manages Docker applications on the local machine.

## Docker container
A _Docker container_ is a virtual machine that runs on the local machine.

## Docker image
A _Docker image_ contains instructions to build a container. 
In other words, a Docker container is a specific implementation of a Docker image.
An image can used in Docker Desktop to build multiple containers.

## Docker Hub
The Docker image for JKG distributions is stored in a public repository of [Docker Hub](https://hub.docker.com/).
Because the image is public, logging into Docker Hub is not necessary.

# neo4j
The Docker container of a JKG distribution hosts an instance of [neo4j](https://neo4j.com/) Community Edition server.
A neo4j server provides access via the neo4j Browser web application.

# External bind mount
The database files for the JKG distribution's neo4j server are not in the Docker container itself; instead, they are 
in folders in the distribution on the local machine. 

The neo4j server connects to the database files by means of an _external bind mount_ in the 
Docker container. In other words, the external bind mount is a pointer to files located outside of the container.
