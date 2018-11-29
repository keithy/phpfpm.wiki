# Ambition to be the best **phpfpm** container available

* Platform validation tests!
* Architecture agnostic: arm, x86 etc.
* Built on Alpine for small size, speed, and security.
* Suitable for perfectionists and production.
* Developer, Staging and Production configuration options.
* PHP 5.6,7.1,7.2,7.3rc
* Up there wth [Laradoc](https://github.com/laradock/laradock)'s php-fpm (but alpine) 
* Supporting [Bedrock](https://roots.io/bedrock/) Wordpress. 
* Support the Bleeding Edge (alpine packages are usually behind)
* Best practice USER policy.
* Capture detailed knowledge needed to install extensions into php.
* Plan for **re-use** - the core of this container is a build script - not docker specific!

# Customers/Audience
* Would Rasmus use it?
* Would [David Négrier](https://thecodingmachine.io/building_the_ultimate_general_purpose_php_docker_image) Use It?
* Would Bret Fisher use it?

# Target Deployment
* Containers specified by docker-compose yaml
* Composable systems built from docker-compose specifications.
* Deployment via Docker swarm(?)
* Deployment via other platforms (useful outside of docker)