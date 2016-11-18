# What is this?
This Aquatic services are a set of services that work in tandem to: collect data from text sources, store the collected text data, provide API access to the collected data, and display information about the collected data.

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
# What needs to be worked on/still needs to be done?
