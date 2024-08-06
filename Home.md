# Docker Containers:

### Why Containers:
Before the advent of virtualization, people used to run a single operating system on an entire server. Nowadays, before installing any OS on a given hardware server, there is a tool called a hypervisor. A hypervisor is used to divide the server's resources into multiple virtual servers. An example of this is VMware ESXi, which can be preinstalled on the hardware.
A Virtual Machine (VM) is a virtualization of the hardware, while containers represent a virtualization of the software. This means there will be a single OS on the machine, with a Docker engine running on top of it, and then containers running within that environment.

### Install docker
`sudo apt update`
`sudo apt install apt-transport-https ca-certificates curl software-properties-common`
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
`sudo apt update`
`sudo apt install docker-ce`
`sudo systemctl start docker`
`docker --version`
To see the status of Docker engine : 
`sudo systemctl status docker`

### Images
A Docker image is a lightweight, standalone, and executable software package that includes everything needed to run a piece of software, including the code, runtime, libraries, environment variables, and configuration files. 
The most commonly used Docker images are those that provide essential services, development environments, and application frameworks. Here are some of the most popular Docker images:

1. **Ubuntu** `docker pull ubuntu`
2. **Alpine**: `docker pull alpine`
3. **Nginx**: `docker pull nginx`
4. **Redis**`docker pull redis`
5. **MySQL**: `docker pull mysql`
6. **PostgreSQL**: `docker pull postgres`
7. **Python**:`docker pull python`
8. **CentOs** `docker pull centos`

To find more, go to docker hub, or create you own docker image, docker tag.

### Launch container:
`docker run -t -d --name ContainerName Image`
**Example**: `docker run -t -d --name container1 centos`

### To see the running containers 
`docker ps`

### Go inside of a container
`docker exec -it container1 bash`

### To stop a container : 
`docker stop containerName`

### To restart a container : 
`docker start containerName`

### To see the status of your containers 
  `docker stats`

## Example : 
Here is an image of a website: _thenetworkchuck/nccoffee_, with the tag : _frenchpress_
download the container image:
	`docker pull thenetworkchuck/nccoffee:frenchpress`
Create the container
 `docker run -t -d -p 80:80 --name nccoffee thenetworkchuck/nccoffee:frenchpress`
  -p: For the port 80: From docker container to our host
Grap the ip address of you VM and copy it into the browser and you can see the website runing on the container!!




