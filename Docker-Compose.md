Allow to setup and manage multiple containers in an easy way. One configuration file, that replace multiple `docker run / docker build` commands. Works ONLY on one host/machines.
<br/>
* You can create a docker command first and then transform it into a docker-compose file.
* By default, when you shut down docker-compose services all running containers will be removed.
* You can specify the `network` inside compose file, but by default, docker will do it for you. So when docker-compose file will be running, all services will be bound to one network automatically. 
<br/>

> Commands
* `docker-compose up` - to run config file (pull/build all required images)
* `docker-compose up -d` - to run config file in detached mode
* `docker-compose down` - to stop and remove all services, but it's NOT delete volumes
* `docker-compose down -v` - to stop and remove all services + volumes