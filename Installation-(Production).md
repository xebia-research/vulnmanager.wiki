## Installation 
Production installation is easy, as everything is run with Docker.

The installation steps are as follows:

1. git clone this repo
2. cd into this repo
3. run 'docker-compose build' and wait for it to finish.
4. run 'docker-compose up -d'

### Notes on Docker, and our implementation
During installation, it runs everything self-contained.
This means `mvn install`, `ng build` and their dependencies are loaded upon build. This makes the process less efficient and much slower. However, this also makes for a 2-dependency setup ideal for getting up and running with less hassle.

This can be improved upon with separate Maven and Angular/CLI containers, since DockerFiles now support Multi-Stage building. A middle-ground would be having maven on your __host__ and using the compiled .jar from the host for the Docker-container.