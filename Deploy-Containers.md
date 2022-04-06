# Deploy Containers

## Things to Watch Out
* Bind Mounts shouldn't be used in Production. Use COPY instead. No volumes as well. Code should not be changed on prod!!!
* In some cases you may need build process (React app)
* Multi-Containers Project may be split between different hosts
