Production installation is a breeze as everything is run with Docker.

The installation steps are as follows:

1. git clone this repo
2. cd into this repo
3. run 'docker-compose build' and wait for it to finish.
4. run 'docker-compose up -d'

During installation, it runs everything self-contained.
This means `mvn install`, `ng build` and their dependencies are loaded upon build. This makes the process less efficient and much slower. This can be improved upon with separate Maven and Angular/CLI containers, since DockerFiles now support Multi-Stage building. 
However, this also makes for a 2-dependency setup ideal for getting up and running with less hassle.