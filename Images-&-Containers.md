# Images & Containers
>**Containers:**
- Running "unit of software".
- Run and execute the code.
- Basically the final layer of the Image, that runs code.
- Every new container build from the same Image do not copy the code, environment, etc. from that Image. Docker just add another layer above.
- Docker allow us to copy files in/out Container.
- Containers have a Read-write mode.

><a name="images"></a>**Images:**
- Blueprint for container.
- Contains the code + requirements tools (environment) to run that code.
- Based on one image, we can create multiple containers.
- Images locked when you build them. App code it's a snapshot which copied into. So Images are Read-Only!
- Every command in Image represent layers and this layers are cached.
- When Image rebuilds, Docker re-run only the parts that were changed. Non-changeable things are pulling from cache.