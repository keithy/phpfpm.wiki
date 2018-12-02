For development/debugging run `docker-compose up` from within the phpfpm directory,
and it will use the docker-compose.yml file provided.

Before building, choose the starting image in the `docker-compose.yml` by un-commenting the desired FROM: line.

When `docker-compose up` is performed within this directory it will build and launch the 
initial official image and build a base image including the compiler and other build-dependencies, but without any of the optional modules.

Note the volume mount of the /build directory which persists your changes and allows you to edit the build scripts outside of the container.

Edit the build file of your choice (e.g. Buildfile.sh) to select
the module whose build/compilation is under test. `(i.e. ADD_YAML=true) `

Either go into the container (specifying user 0), or execute that Buildfile directly e.g.:
 
```
# #> docker exec -tiu 0 phpfpm_test_1 /bin/sh /build/Buildfile.sh
```
To reset the image to the initial starting point: `docker-compose up --force-recreate -d`

To rebuild the base image: `docker-compose build --no-cache test`
##### docker-compose.yml
```
version:'2'
services:
  test:
    entrypoint: ["sh", "-c", "sleep 2073600"] # for build development
#   command: [ "php-fpm" ]
    image: phpfpm-alpine
    build: 
      context: .
      args:
#       FROM: php:5.6-fpm-alpine
        FROM: php:7.2-fpm-alpine
#       FROM: php:rc-fpm-alpine
        BUILDFILE: /build/Buildfile-none.sh
        UID: 889
    volumes:
      - ./root/build:/build
```