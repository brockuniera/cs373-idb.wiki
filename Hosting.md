#Hosting

## Rackspace Carina
We are using the Rackspace Carina runtime environment to host our containers. Carina is a portable infrastructure that contains container-native tools with good performance. We spun up a cluster on Rackspace Carina on which to host the various containers we are using for the Python web application. Basically using Rackspace Carina can be described as; add a cluster, receive Docker Swarm. Carina makes use of Docker Swarm for us to deploy our containers to. Docker Swarm is a where the systems are deployed and is a major piece of the clustering technology. 

![](https://github.com/brockuniera/cs373-idb/blob/dev/app/static/img/carina_cluster.png)

## Docker Tools
To interface with our containers and manage them as well as the images we are using, we are using the Docker tool set. Docker is a free open platform with a large set of tools for multiple operating systems. It meshes very well with the Carina clusters and infrastructure. Our group has one Windows machine, three Macs and one Linux machine and we were all able to set up the Carina clusters and Docker tools successfully in sync with each other. Docker allows us to build containers, images and networks in order to associate them with our Carina cluster to serve our application to the internet.

![](https://github.com/brockuniera/cs373-idb/blob/dev/app/static/img/docker_logo.png)

### Docker Compose
Docker Compose is a major tool that we make use of when building our application. Docker Compose allows us to stitch together our various containers (database, load balance/web server, python application) in a way that they work smoothly together. Docker Compose makes use of docker-compose.yml (YAML or Yet another markup language), which are formatted structured files that describe how the application should be built and interleaved together. We use a docker-compose.yml files for setting up our local development environments, and we use docker-compose-prod.yml for setting up our production environment. 

## Web Application Stack 
We are using Nginx as our webserver/load balanced. Nginx, combined with our Python Flask (Python's web framework) application, allows us to serve dynamic content on our web application. We are making use of Gunicorn for our web server gateway interface for our Python application. As our database we are using MySQL. Carina, Docker, and Docker Hub make setting this interleaved container application work smoothly in a contained environment.  

## Docker Hub
We make use of Docker Hub to pull and use pre-built clean images (such as Cirros, Python, MySQL, nGinx). We also use Docker Hub as a host in which we push our application images to (database image, load balance/web service image, and application image). When we make changes that need to be pushed to our web application we build the changed images and push them to Docker Hub. Once the updated images have completed being pushed to Docker Hub we make use of Docker Compose to, almost magically, stitch our various containers together and build the entirety of our application. The application is then served up the Carina cluster and the associated cluster IP is connected to our domain name, "austinfoodfor.me".

## Domain 
We acquired our domain name through Namecheap for free. We were able to reserve the domain, austinfoodfor.me, for ourselves in which to associate our Carina cluster's associated IP address. On Namecheap we added an "A Record" (and removed all the others) that is the IP address of our Carina cluster's webserver, which associates the domain name with our web application. 

## Common Docker Workflow
To test our web application locally we follow a common flow. First we need to download the Docker Toolbox to get access to the Docker Quickstart Terminal. Once we have the Docker Quickstart Terminal we spin up the default virtual machine. From there we change directories to our cloned Github project which contains our docker-compose files that flesh out our Python web application. From there we run "docker-compose up" to build the various docker containers, networks, and connect them to each other. To create and populate the database we run "docker-compose -run --no-deps app python setup_db.py create_db". This uses the Flask manager module to invoke setup_db.py's create_db file which uses sqlalchemy to build and populate the database. From there we can check the local IP address of our default virtual machine that is running in Docker Quickstart Terminal by running "docker-machine ip default". We then paste this IP address in the browser of our choice and observe our running application and its underlying database. 