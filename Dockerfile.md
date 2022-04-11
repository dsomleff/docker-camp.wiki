# Dockerfile
`Dockerfile` is a list of instruction for building image, which describe how container should be setup.
- Every instruction in Dockerfile represent layer. Layer based architecture. More on that in Images & Containers section.

>**Syntax:**
- `FROM` - on top of what technology (based image) we would like to build our image. Without this line you will receive an error.

- `COPY` - list of files which should go to the image (code base).
  - `COPY . .` - first dot is all files around Dockerfile. Second dot - where this files should be stored.

  - `COPY . /app` - put all code from the root on local machine into container folder named __app__.
- `RUN` - specify which command should be run inside the container, when image is build. `RUN npm install` e.g..
- `CMD` - this line will be executed when container is running. `CMD ["node", "server.js"]` e.g.. Without this line CMD of based image will be executed. This line should be ALWAYS the last line in the dockerfile.
- `EXPOSE` - let docker know what port shout be expose from container to local system. Doesn't do anything. Only for documentation purposes.
- `WORKDIR` - by default all commands run in the container's root folder. WORKDIR allows to specify folder for running commands.
- Multiple usage of `FROM` is supported and called multi-stage builds