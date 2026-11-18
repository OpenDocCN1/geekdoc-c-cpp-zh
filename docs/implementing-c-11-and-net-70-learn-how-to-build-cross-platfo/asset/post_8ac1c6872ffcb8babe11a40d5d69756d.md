
look at it shortly. But first, we will look at a more basic orchestration-like functionality that can be achieved by using Docker Compose.

## Basic orchestration with Docker Compose

Docker Compose is a tool that is included with Docker. It uses YAML files to launch multiple Docker containers together. There are some other orchestration capabilities, such as the ability to launch the containers in a specific order and pre-configure individual containers to restart if they are stopped due to an error. But these are the limits of Docker Compose.

To use Docker Compose, we will need to create a YAML file. By convention, the file is called docker-compose.yml. But we can give it any name. If we do that, we will have to explicitly specify it in the Docker Compose commands.

If you are working on a Windows machine and using Visual Studio as your IDE, you can add the Docker Compose orchestration support to your application simply by right-clicking on your project, clicking Add | Container Orchestration Support, as shown in figure 11.3:

![](img/265a42bff2d6586a2228a1507e329219_327_0.png)

Figure 11.3: Adding Docker Swarm orchestration to a .NET app

This will create some files in the root of the solution. The main file used by Docker Compose is the docker-compose.yml, which will have content similar to the following:

```
version: '3.4'

services:
linuxcontainerexample:
image: ${DOCKER_REGISTRY-}linuxcontainerexample
build:
context: .
dockerfile: LinuxContainerExample/Dockerfile
```

This file may contain multiple services, but in the preceding example, it contains only one service. Each service in the services section has its name. In the preceding example, our service is called **linuxcontainerexample**.

Then, we provide some instructions to either build an image for the container or pull an existing one. In our example, we are building a new image from a Dockerfile located under a specific relative path. The image field allows us to set the name of the image. We can also use environment variables, like the `${DOCKER_REGISTRY-}` value in the image name, as shown in the preceding example.

Now, to launch a distributed application and create all the required containers, we can run the following command in the directory of our YAML file:

```
docker-compose up -d
```

In this example, we are running all the containers in the detached mode by specifying the -d flag. But we could also run them in an interactive mode by omitting this flag. To bring down the containers, we could execute the following command:

```
docker-compose down
```

This concludes the overview of the basic Docker Compose orchestration. This orchestration mechanism is very limited and is only suitable for either very basic applications or a temporary development setup. Now, we will have a look at a more advanced Docker Swarm orchestration mechanism.

## Starting Docker Swarm

Just like Docker Compose, Docker Swarm comes with Docker. But it is way more advanced as an orchestration mechanism than Docker Compose. It is suitable for production-grade deployment of scalable distributed applications, as it is capable of running across multiple machines, automatically distributing containers between machines, detecting and reacting to hardware failures, and scaling individual microservices by replicating them.

Docker Swarm is a cluster of coordinated nodes, which can be represented as either physical or virtual machines. To start a Docker Swarm, we will need to execute the following command, which will create a master VM that will serve the role of an orchestrator:

```
docker swarm init
```

The output of this command will show the command that needs to be executed to join the Swarm. It will be unique to a specific Swarm instance, as a unique join token needs to be generated. It will look similar to the following:

```
docker swarm join --token SWMTKN-1-bj1jtc2l4e4bq5s4q748vt6f1ryx3ghrwe2zxqlcakh7u15x-csqtvb1ydyh7nge5m9wgixu0 192.168.65.3:2377
```

If we ever need to remind ourselves what the command is, we can execute the following command on the machine hosting the Swarm:

```
docker swarm join-token worker
```

Once we execute the `docker swarm join` command, we can start adding services to the Swarm. We can also dictate how many replicas of each service we want to add. For example, the following command adds three replicas of a container based on the `basiccontainerapp:1.0` image and gives this service the name of `basic-service`:

```
docker service create --replicas 3 --name basic-service basiccontainerapp:1.0.0
```

If we want to see what services are present in our Swarm instance, we can execute the following command:

```
docker service ls
```

The output of this command should be similar to the following:

| ID | NAME | MODE | REPLICAS | IMAGE | PORTS |
|---|---|---|---|---|---|
| kgd33x7zae3l | basic-service:replicated | | 3/3 | basiccontainerapp:1.0.0 | |

We can also remove all instances of a specific service by executing the following command:

```
docker service rm basic-service
```

If the specified service was the only service present in the Swarm, the output of the `docker service ls` command should be as follows:

| ID | NAME | MODE | REPLICAS | IMAGE | PORTS |
|---|---|---|---|---|---|

If we want a specific node to be removed from the Swarm, we can execute the following command:

```
docker swarm leave
```

If we want to dissolve the Swarm, we can execute this command on the main node and add the `--force` flag to it.

Docker Swarm is not the only way of orchestrating Docker containers in production. Another popular platform is Kubernetes, which we will have a look at next.

## Orchestrating applications with Kubernetes

Kubernetes is a popular container orchestration platform that was originally created by Google. It is more suited for large-scale distributed applications than Docker Swarm. This is because it has many additional features that make such a process easy. For example, groups of related containers can be organized into the so-called “pods”. Also, Helm charts allows us to quickly build a distributed application based on a pre-defined pattern.

### Installing Kubernetes on Linux

On a Linux machine, we can install the minikube tool that will represent a development version of the Kubernetes server. If we have a machine with x64 CPU architecture, the commands will be as follows:

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

For an ARM64 machine, the commands will be as follows:

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64
sudo install minikube-linux-arm64 /usr/local/bin/minikube
```

Then, we will need to install the kubectl tool that will allow us to interact with the cluster. The download command will be as follows on an x64 machine. We will need to replace the amd64 part with amd64 on an AMD machine:

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Then, we will need to install it, which we can do by executing the following command:

```
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

### Installing Kubernetes on Mac

Mac OS can also use minikube as the Kubernetes server in the development environment. The download and installation commands will be as follows for a Mac with an Intel CPU chip:

```
curl -Lo https://storage.googleapis.com/minikube/releases/latest/
minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
```

The commands will be as follows for a device with an Apple Silicon chip:

```
curl -Lo https://storage.googleapis.com/minikube/releases/latest/
minikube-darwin-arm64
sudo install minikube-darwin-arm64 /usr/local/bin/minikube
```

We can then download the kubectl tool by executing the following command, where amd64 option in the path is used for the Intel chip device version, and arm64 is used for the Apple Silicon version.

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
```

Next, we will need to execute the following commands to make the kubectl available in the terminal:

```
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
sudo chown root: /usr/local/bin/kubectl
```

### Installing Kubernetes on Windows

On Windows, the simplest way to install Kubernetes is via Docker Desktop. We can do so by right-clicking on the Docker Desktop icon in the taskbar tray, selecting Settings, navigating to the Kubernetes section, and checking the Enable Kubernetes option, as shown in figure 11.4:

![](img/265a42bff2d6586a2228a1507e329219_331_0.png)

Figure 11.4: Enabling Kubernetes on Docker Desktop on Windows
