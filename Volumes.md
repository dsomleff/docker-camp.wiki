# Volumes
*Allow to store data in containers WITHOUT knowing where data stores.*
- Volumes are folders on your local machine, which are made available into containers. It works in both direction: local -> container and container -> local. If container will be removed, volume (data inside volume) survives.
- Volume could be anonymous or named. In both cases Docker set up a folder on your local/host machine; exact location is unknown. The only way to find this - use `docker volume` commands.
- Anonymous volume (including your local folder) will be always deleted after container was removed.
- Named volume (including your local folder) will be survive after container was removed.
- Named volume is great for data which should be persistent and don't need to edit or view directly, because we don't have access to it.
- Anonymous Volume removed only when you start / run a container with the `--rm` option. If you start a container without that option, the anonymous volume would NOT be removed, even if you remove the container.
- Volumes works in read/write mode, but by using specific syntax, we can make them read only.