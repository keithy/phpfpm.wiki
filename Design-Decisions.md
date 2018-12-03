# Simplicity Simplicity Wherefore Art Thou...
Existing solutions can be very complex (e.g. [mlocati/docker-php-extension-installer](https://github.com/mlocati/docker-php-extension-installer/blob/master/install-php-extensions) )

#### Keeping things simple by:
* Keep all URLs in a single file
    * (rather than having a file of urls for each php version)
* Extension installation code is in one place for all versions of PHP
    * Extensions are installed one by one
* Simple pattern for selecting code based upon PHP version
    * Uses Case pattern matching on PHP_VERSION
    * Case is supported by buzybox's ash (patterm matching in if statements is not)
# Docker the anti-pattern?
We agree on one thing: the Docker runtime environment is useful for packaging, testing, and deployment.

* Docker-compose files define how containers interact with the Docker runtime. 
* Dockerfiles define how the application within the container interfaces with Docker.

Frequently we find Dockerfiles taking on numerous additional responsibilities, they often include metadata (the creator, versions etc), interface definition (ports, volumes), an entire build environment without any tools/logs/debugging/intelligence, and only a single invocation option.

Conclusion: The definition of how the container interfaces with the runtime can be provided by docker-compose and the rest can be moved into the application, the Dockerfile is effectively redundant and can be minimal.

Not the only ones to think like this: 
* https://hub.docker.com/r/thecodingmachine/php/~/dockerfile/
* https://stackoverflow.com/questions/37089162/docker-compose-volume-mount-before-run

The Result: https://github.com/keithy/phpfpm/Dockerfile

# Multi-stage or Single-stage builds
Originally the plan was to move as much configuration selection into the docker-compose file as possible. Even to have multistage builds directed from a docker compose file such that a base image with build dependencies would be created first, and the actual build and tidy up be moved to separate build stages. However, it was found that once the image reaches a certain size the layers of a docker file, even a simple ARG command would take such a long time that the second stage build would take longer to start and process the arguments than running the whole build from scratch.

The conclusion of the experimentation is to remove as much as possible, even the specification of the USER, from both docker-compose and the Dockerfile in the interests of simplicity and speed.

Instead the development process involves building an image with no modules, and going into the container itself to test out different build scripts, until everything works. The result is then published as a script which can be selected in the docker-compose file.