Docker building image is avilable at [Docker Hub](https://hub.docker.com/r/guysoft/custompios/).

To use it go the folder of your distro and run:

```
cd distro/src
docker run guysoft/custompios:devel -v ./:/distro --name mydistro_builder --devvice /dev/loop-control
```

You can also use this example ``docker-compose.yml`` in ``distro/src``:

```
version: '3.6'

services:
  custompios:
    image: guysoft/custompios:devel
    container_name: mydistro_builder
    tty: true
    restart: always
    privileged: true
    volumes:
      - ./:/distro
    devices:
      - /dev/loop-control

```

Note: you are mounting the src folder of your imgae to the docker container.


To build a variant on the machine simply run:

    docker exec -it mydistro_builder /CustomPiOS/nightly_build_scripts/custompios_nightly_build

Your image would be created as a zip file at ``distro/src/workspace``
If you are buildng a variant it will appear in ``distro/src/workspace-{variant-name}``