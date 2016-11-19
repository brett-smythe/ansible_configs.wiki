# Prerequisites
* At least one running instance of Debian jessie
* An installed text editor on that instance
* Static IP addresses for intended service hosts
* openssh server installed
* Twitter API application access [tokens](https://dev.twitter.com/oauth/overview/application-owner-access-tokens)

# Jenkins Setup
This is all done on the parent node/deployment server
* apt-get update/upgrade
* apt-get install git
* install jenkins
    * Using the directions from [here](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu)
    * `wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -`
    * `sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'`
    * `sudo apt-get update`
    * `sudo apt-get install jenkins`
        * If you see an error, once more: `sudo apt-get install jenkins`
    * Go to `<your_ip_address>:8080` and enter the password as directed
    * Install suggested plugins
    * Install these additional plugins:
        * Global Variable String Parameter
        * SCM Sync Configuration Plugin
        * ShiningPanda Plugin
    * Restart Jenkins
    * sudo su jenkins
    * ssh-keygen
    * In your jenkins dashboard:
        * Credentials > Jenkins > Global Creds > Add Credentials:
            * Select: SSH Username with private key
            * Select: From the Jenkins master ~/.ssh
        * Configure System > SCM Sync Configuration > Git > https://github.com/brett-smythe/aquatic_jenkins.git
        * Click reload config from SCM
        * Restart jenkins
        * Manage Jenkins > Configure System > Global Properties > List of Variables > PYPI_SERVER: <ip_address>

# Service Hosts Setup
This is all done on the parent node/deployment server
* `sudo addgroup pypidist`
* `sudo adduser jenkins pypidist`
* `apt-get install ansible`
* Add jenkins ssh key to root account's `.ssh/authorized_keys` on all hosts including the parent node
    * This may require running `ssh-keygen` as root
    * Either ssh to each host as jenkins or disable ssh host key checking for the parent IP address
* jenkins ssh key to it's own `.ssh/authorized keys` on the parent node
* As the jenkins user on the parent node:
    * `cd`
    * `mkdir repos`
    * `cd repos/`
    * `git clone https://github.com/brett-smythe/ansible_configs.git --recursive`

* Using your text editor of choice edit `/etc/ansible/hosts` and add:
```
# Below each of the entries like the one below you will need to add the IP address of the hosts
# you want each service to run on. This requires static IP addresses. For example:
#
# [web-db]
# 192.168.1.10

[web-db]

[api-db]

[eleanor-service]

[interns-twitter]

[oseary-service]

[steve-zissou-service]

[pypi]

[aptly]

[graphite-host]

[jenkins]

[jenkins-worker]
```
* Create the file `aquatic_vars.yml` in the root of the ansible_configs repo, containing:
```
twitter_consumer_key: <your_twitter_consumer_key>
twitter_consumer_secret: <your_twitter_consumer_secret>
twitter_access_token_key: <your_twitter_access_token_key>
twitter_access_token_secret: <your_twitter_access_token_secret>

pg_uname: eleanor
pg_pwd: <password_for_postgres>
pg_ip_address: <postgres_host_ip_address>
pg_db_name: eleanor

# If your ip address is something like 192.168.2.10, you'll want 192.168.2.0 below
ip_routing_prefix: <ip_routing_prefix>

graphite_secret_key: <create_a_graphite_secret_key>
```
* Run the following ansible playbooks:
    * `ansible-playbook pypi_setup.yml`
    * `ansible-playbook graphite_setup.yml`
    * `ansible-playbook eleanor_setup.yml`
    * `ansible-playbook steve_zissou_setup.yml`
    * `ansible-playbook interns_setup.yml`
    * `ansible-playbook aquatic_auth_setup.yml`
    * `ansible-playbook jenkins_setup.yml`
    * `ansible-playbook aptly_setup.yml`

# Setup a Jenkins Worker (Optional)
In my working environment I used a raspberry pi for a worker node and a jenkins builder node for armhf
* On your jenkins worker node (same IP as above in ansible hosts) as the jenkins user:
    * `mkdir -p /home/jenkins/builds`
    * add the parent node's jenkins user ssh key to `./ssh/authorized_keys` on worker node's jenkins user
*add the worker node's jenkins ssh key to the parent node's jenkins user `.ssh/authorized_keys`
* In the jenkins dashboard
    * Manage Jenkins > Manage Nodes > New Node > Permanent Agent
    * Remote root directory > /home/jenkins/builds
    * labels > `<your_label_here>` (if you want to use the existing jobs I used for raspbian set the label to `armhf`)
    * Usage > Only build jobs with label matching
    * Launch method > Launch slave agents on Unix machines via SSH
    * Host > `<ip_address_of_worker_node>`

# Setup Aptly Configs
This is all done on the parent node/deployment server
* `su jenkins`
    * `gpg --gen-key`
    * `aptly repo create -architectures=amd64,armhf,i386 -distribution=jessie internal-jessie`
    * `aptly publish repo -architectures=amd64,armhf,i386 -distribution=jessie internal-jessie`
    * `aptly publish update -architectures=i386,amd64 jessie`

# Build and Deploy Services
===================
* For each build ensure that:
    * This project is parameterized (checked)
    * Global Variable String Parameter
        * Name: `PypiServer`
        * Default Value: `${PYPI_SERVER}`
* Build aqautic_twitter
* Build eleanor_client
* Build eleanor
* Deploy eleanor
    * On eleanor-service host(as defined above in ansible hosts)
    * `su eleanor`
    * `cd /usr/share/python/eleanor/lib/python2.7/site-packages/eleanor/models`
    * `/usr/share/python/eleanor/bin/python model_setup.py`
* Build interns-twitter
* Deploy interns-twitter
* Build steve-zissou
* Deploy steve-zissou