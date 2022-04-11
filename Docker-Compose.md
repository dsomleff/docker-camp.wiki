Allow to setup and manage multiple containers in an easy way. One configuration file, that replace multiple `docker run / docker build` commands. Works ONLY on one host/machines. Works perfectly for local development, but for production deployment it's not convenient, because host provider needs all info (like CPU) to run your services and your local machine doesn't care about this things.
<br/>
* You can create a docker command first and then transform it into a docker-compose file.
* By default, when you shut down docker-compose services all running containers will be removed.
* You can specify the `network` inside compose file, but by default, docker will do it for you. So when docker-compose file will be running, all services will be bound to one network automatically. 

## Syntax
- `version` - MUST be specified, it's configure the feature available for running compose commands
- `services` - list of containers that should be present, containers names it's up to you
- `volumes` - docker should be aware of what volumes it should create for your services 
<br/>

for each service the same logic applies:
- `image` - if container should be build on existed image
<br/>

or
- `build: ./path_to_dockerfile` - if container should be build on existed Dockerfile.
```js
// long form for build
build:
      context: ./backend
      dockerfile: Dockerfile-dev
      args:
        some-args: 1
```
- `volumes` - self explanatory. check the repo' code for more detail
- `environment` - to specify env variables like: <br/>
```js
- MONGO_INITDB_ROOT_USERNAME=max
- MONGO_INITDB_ROOT_PASSWORD=secret

//or

MONGO_INITDB_ROOT_USERNAME:max //you don't need dashes in front of the line if you have key:value pairs
```
<br/>

or
- `env_file: path_to` - if you have separate env files
<br/>

- `networks: network_name` - if you would like to have a specifically named network. otherwise docker will create it for you 
- `ports: host port:container internal port` - self explanatory. check the repo' code for more detail
- `depends_on: service_name` - specify the services that you need to run the current service. by using this, you now able to `up` all services from depends_on section by running only the service that contains it. `docker-compose up service_name` will up services from depends_on section. 
- to run service in interactive mode (`-it` flag) use `stdin_open: true` and `tty: true`
- `container_name` - to set your own name for container.
- `entrypoint: ["your", "command"]` - allows to overwrite/add additional commands into Dockerfile from docker-compose file.
- `working_dir` = WORKDIR section in Dockerfile.

## Commands to run
* `docker-compose up` - to run config file (pull/build all required images)
* `docker-compose up -d` - to run config file in detached mode
* `docker-compose down` - to stop and remove all containers, but it's NOT delete volumes
* `docker-compose down -v` - to stop and remove all services + volumes
* add `--build` flag to rebuild images and then up services if you change something in Dockerfiles.
* `docker-compose run service_name command` - to run utility services and interact with them. DO NOT remove containers. use `--rm` flag for it.