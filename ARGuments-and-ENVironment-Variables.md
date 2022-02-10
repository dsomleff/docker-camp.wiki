# ARGuments and ENVironment Variables
Docker support build-time Arguments and runtime Environments variables.
>ARGS
- Available ONLY inside Docker
- Set on `docker build` via `--build-arg`

>ENV
- Available inside Docker AND application code
- Set via Dockerfile or `--env` on `docker run` or `.env` file
- Inside Dockerfile we use `ENV` directive