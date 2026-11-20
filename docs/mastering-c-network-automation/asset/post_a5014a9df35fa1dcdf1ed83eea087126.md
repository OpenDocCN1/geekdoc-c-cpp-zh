
$ docker run --network=my_external_network my_image

## Overlay Network

Docker also supports overlay networks, which can be used to connect containers across multiple hosts. Overlay networks can be created using Docker swarm mode.

To create an overlay network named my_overlay_network, run the following command:

```
$ docker network create --driver=overlay my_overlay_network
```

Once the network is created, containers can be attached to it using the --network flag when running the container.

## Docker Network Commands

To manage container networks, Docker provides several commands, including:

- docker network ls: Lists all available networks.
- docker network create: Creates a new network.
- docker network connect: Connects a container to a network.
- docker network disconnect: Disconnects a container from a network.
- docker network inspect: Displays detailed information about a network.
- docker network rm: Removes a network.

## How to Use Docker Commands

To practically manage container networks in Docker, follow these steps:

### List available networks

Use the docker network ls command to list all available networks.

```
$ docker network ls
```

### Create a new network

Use the docker network create command to create a new network.

```
$ docker network create my_network
```

### Attach a container to a network

Use the --network flag when running a container to attach it to a network.

```
$ docker run --network=my_network my_image
```

### Disconnect a container from a network

Use the docker network disconnect command to disconnect a container from a network.

```
$ docker network disconnect my_network my_container
```

### Display detailed information about a network

Use the docker network inspect command to display detailed information about a network.

```
$ docker network inspect my_network
```

### Remove a network

Use the docker network rm command to remove a network.

```
$ docker network rm my_network
```

By managing container networks in Docker, containers can communicate with each other and with external networks, which is essential for building complex applications using containers.

## Summary

In this chapter, we discussed Docker and its role in modern software development. We started by discussing the concept of containers, which are lightweight, portable, and self-contained environments that can run applications and services. Containers have become increasingly popular because they allow developers to package their applications along with all of their dependencies and configurations, which makes it easier to deploy and manage them across different environments.

Next, we discussed Docker networks, which are virtual networks that allow containers to communicate with each other and with the outside world. There are several types of Docker networks, including bridge networks, overlay networks, and macvlan networks. We discussed each type in detail and provided examples of when to use them.

We then moved on to the practical aspects of using Docker. We discussed the steps to install Docker on a Linux system, including how to configure it for C++ development. We then discussed Docker images, which are the building blocks of containers. We provided a step-by-step demonstration of how to build a Docker image for a C++ application.

After that, we discussed how to run containers using Docker. We provided a demonstration of how to run a container from a Docker image and how to access it from the host system.

We then discussed automation in Docker, which involves using tools like Docker Compose and Kubernetes to manage containers and orchestrate them across different environments. We provided a brief overview of these tools and their capabilities.

Finally, we discussed the importance of managing Docker networks and how to do so using the Docker CLI. We demonstrated how to create, inspect, and delete Docker networks.

In summary, this chapter covered the basics of Docker and containers, including installation and configuration, building Docker images, running containers, and managing container networks. We also touched on automation and orchestration, which are important considerations for managing large-scale container deployments. With the help of these practical demonstrations, readers should have a good understanding of how to use Docker and containers in their C++ development workflow.

## CHAPTER 7: CONTAINER ORCHESTRATION AND WORKLOAD AUTOMATION

### Understanding Container Scheduling

Container scheduling is a method of managing the deployment and scaling of containers across a cluster of nodes or servers. Container orchestration tools, such as Kubernetes or Docker Swarm, provide a means of automating the deployment and management of containerized applications across multiple hosts or machines.

In a containerized environment, applications are packaged and run within containers, which are portable and can be easily moved between different environments. Container orchestration tools provide a way to manage these containers and ensure that they are running efficiently and effectively.

Container scheduling involves several key components, including resource allocation, load balancing, and scaling. Resource allocation ensures that containers are running on the appropriate nodes and that they have the necessary resources to operate efficiently. Load balancing ensures that network traffic is distributed evenly across the available nodes, reducing the likelihood of overloading any one node. Scaling ensures that additional containers can be deployed or removed as needed, depending on changes in demand or other factors.

Network automation can provide several benefits to container orchestration, including:

- Automated configuration: By automating network configuration, it becomes easier to deploy and manage containers across multiple hosts or machines. Network automation tools can ensure that network settings are configured consistently and accurately across all nodes in the cluster.
- Dynamic scaling: Network automation can be used to automatically adjust network configurations as containers are added or removed from the cluster. This ensures that the network is always optimized for the current load and that resources are used efficiently.
- Self-healing: Network automation can be used to automatically detect and correct network failures, reducing downtime and ensuring that the cluster remains operational.
- Enhanced security: Network automation can be used to automatically configure security settings and apply security policies across the entire cluster. This ensures that the network is secure and that containers are protected from external threats.

In summary, container scheduling is a critical component of container orchestration, and network automation can provide several benefits to the process. By automating network configuration, scaling, and security, container orchestration becomes more efficient, reliable, and secure.

### What is Service Discovery?

Service discovery is the process by which a system or a software component can automatically find and locate other services or resources that it needs to function. In a distributed computing environment, where services can be deployed across different nodes or machines, service discovery helps to simplify the process of finding and communicating with these services.

In a service-oriented architecture (SOA) or microservices architecture, services are typically deployed in containers or virtual machines. Service discovery helps to manage these services by providing a way for containers or VMs to find and connect with each other. It allows services to be added or removed dynamically without manual intervention, and enables load balancing and failover mechanisms to be implemented.

There are several approaches to implementing service discovery, including:

#### DNS-Based Service Discovery

In this approach, each service is assigned a domain name, and a DNS server is used to map the domain name to the IP address of the container or virtual machine where the service is running. When a client needs to connect to a service, it queries the DNS server for the IP address of the service.

#### Client-Side Service Discovery

In this approach, each client has a local registry of available services, and is responsible for querying the registry to find the IP address of the service it needs to connect to. The registry is typically populated by a service registry or discovery service, which keeps track of the available services.

#### Server-Side Service Discovery

In this approach, a central service registry or discovery service maintains a list of available services and their locations, and clients query the registry to find the IP address of the service they need to connect to.
