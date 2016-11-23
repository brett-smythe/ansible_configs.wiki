# What is this?
This Aquatic services are a set of services that work in tandem to: collect data from text sources, store the collected text data, provide API access to the collected data, and display information about the collected data.

Here's a gif example of the end result:
![zissou demo](http://i.imgur.com/ep8lKSx.gif)

## What are the related repos and what do they do?
* **[eleanor](https://github.com/brett-smythe/eleanor)**: REST API layer over the database containing collected text data. Handles adding and retrieving texts.

    * **[eleanor_client](https://github.com/brett-smythe/eleanor_client)**: Client for all services to use in interacting with eleanor.

* **[interns-twitter](https://github.com/brett-smythe/interns_twitter)**: Worker for pulling text data from twitter using a listing of users stored in eleanor.
    * **[aquatic_twitter](https://github.com/brett-smythe/aquatic_twitter)**: A wrapper around [python-twitter](https://github.com/bear/python-twitter) that interns uses to pull text data from twitter.

* **[steve_zissou](https://github.com/brett-smythe/steve_zissou)/[steve_zissou_static](https://github.com/brett-smythe/steve_zissou_static)**: Flask service for retrieving text data from eleanor and displaying useful information. Currently can graph frequency of a search term by selected twitter users.

## How are the services setup and configured?
* **[ansible_configs](https://github.com/brett-smythe/ansible_configs)**: Configuration data for ansible. This repo is used in the initial setup of hosts for services and in part of deployment/configuration updates.
* **[aquatic_jenkins](https://github.com/brett-smythe/aquatic_jenkins)**: Contains Jenkins configuration for deploying services. In deployment this uses the above ansible_configs as part of it's deployment process.
* **[diamond_configs](https://github.com/brett-smythe/diamond_configs)**: Configuration for [Diamond](https://diamond.readthedocs.io/en/latest/) to collect aquatic services data for [Graphite](https://graphite.readthedocs.io/en/latest/). Currently this only collects data from one service (interns-twitter) but will be expanded to pull data from other Aquatic services.

# What are the requirements?
Currently the ansible/jenkins deploy process is dependent on:
* Using debs to build and distribute the Aquatic services
* Currently [Aptly](https://www.aptly.info/) (used to make the debs available for distribution) is configured for using Debian jessie

# How do I set this up?
[Setting up Aquatic Services](https://github.com/brett-smythe/ansible_configs/wiki/Setting-up-the-Aquatic-Services)

# What needs to be worked on/still needs to be done?
There are a number of areas where areas to improve are readily available including:
* Better security
    * Currently for the deploy/configuration of hosts root is used when a user with selected privileges would likely be a better choice
    * API requests and responses for eleanor are currently in cleartext which depending on larger security configurations may be a target for changes
    * API requests for eleanor are also done without authentication and as above depending on how security is approached may need to be changed
    * Postgres connections are currently more permissive for ease of setup allowing hosts on the same network prefix to connect when allowing only specific address to connect would likely be preferred
    * Group and user permissions could likely also be tightened for services on hosts
* Better test coverage
    * Currently all services have a set of tests that are run as part of the deployment process however not all projects have complete coverage
* Instructions/procedure/infrastructure for a development environment
    * Currently the development environment for parts of steve_zissou is dependent on having access to a running eleanor service (for graphing specificially)
    * Clear instructions are needed for each service's interaction with others and how that impacts doing development work
* Greater service status visibility
    * Currently only interns_twitter is sending any data to graphite, additional configs should be added to diamond_configs to remedy this
    * Were this to be used in any sort of production like environment some alerting would need to be added based on service status
* Forward looking production changes
    * Database migration strategy [alembic](http://alembic.zzzcomputing.com/en/latest/) looks like a good candidate
    * Ability to roll back versioned changes to services
        * This should be relatively easy to setup as using `apt` for installation of services was chosen for this reason