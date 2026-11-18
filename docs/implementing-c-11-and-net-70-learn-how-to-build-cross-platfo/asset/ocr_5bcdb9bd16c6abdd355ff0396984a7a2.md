```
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

# ## Starting Docker Swarm

Just like Docker Compose, Docker Swarm comes with Docker. But it is way more advanced as an orchestration mechanism than Docker Compose. It is suitable for production-grade deployment of scalable distributed applications, as it is capable of running across multiple machines, automatically distributing containers between machines, detecting and reacting to hardware failures, and scaling individual microservices by replicating them.

Docker Swarm is a cluster of coordinated nodes, which can be represented as either physical or virtual machines. To start a Docker Swarm, we will need to execute the following command, which will create a master VM that will serve the role of an orchestrator:

```
docker swarm init
```