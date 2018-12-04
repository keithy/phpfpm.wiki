# Ambition to be a best of class **phpfpm** container
* Aims to be the easiest advanced phpfpm container to customize, test, understand and maintain.
* (to do) Platform validation tests (using [kist](https://github.com/keithy/kist))!
    * Essential antidote for PHP's white screen of death. 
    * Check everything works independently of your application.
    * Platform tests have no dependencies on phpunit/composer etc.
* Architecture agnostic: arm, x86 etc.
* Built on Alpine for small size, speed, and security.
* Suitable for perfectionists and production.
* Developer, Staging and Production configuration options.
* PHP 5.5,5.6,7.1,7.2,7.3rc
* Use canonical sources where possible
    * The official docker php image is built from sources
    * Build extensions from the latest of latests (to support RC asap)
        * get bug fixes without waiting  
        * Bug reporters/Extension developers could use this container (supplying tests) for testing/reporting.
* Up there with [Laradoc](https://github.com/laradock/laradock)'s php-fpm (but alpine) 
* Supporting [Bedrock](https://roots.io/bedrock/) Wordpress. 
* Support the full range: Legacy (5.5) to Bleeding Edge.
* Implement docker best practice USER policy.
* Capture detailed knowledge needed to install extensions into all versions of php.
* Plan for **re-use** - the know-how in this container is a build script - not docker specific!

# Customers/Audience
* Would Rasmus use it?
* Would [David Négrier](https://thecodingmachine.io/building_the_ultimate_general_purpose_php_docker_image) Use It?
* Would Bret Fisher use it?
* Extension developers/maintainers?

# Target Deployment
* Containers specified by docker-compose yaml
* Composable systems built by assembling docker-compose specifications.
* Deployment via Docker swarm.
* Deployment via other platforms (useful outside of docker)