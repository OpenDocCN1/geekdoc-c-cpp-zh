
we conclude, we can just use bucket sort to sort the data. The range is just 1-150 so we need just 151-capacity integral array. Data is under thousands so we do not have to worry about data overflow and we get the solution in linear time O(N).

## CHAPTER 23: SYSTEM DESIGN

## System Design

The section we will look into questions in which interviewer asks to design a high-level architecture of any software system.

**Note**: This is an advanced chapter. It may be that the user is not able to understand it completely. I would suggest that you give it some time to read the chapter and try to read online. The more time you give to this chapter, the better understanding you will get. It may also help if you give multiple rounds of reading.

There are two kinds of questions in this, and which will be asked depends on the type of companies. The first kind of questions is to design some kind of elevator system, valet parking system, etc. In this, the interviewer just wants to test how well you are able to design a system, especially how well your classes are interacting.

The second kind of system design problems is more interesting, in which the interviewer asks you to design some kind of website or some kind of service or some API interface. For example, design google search engine or design some feature of Facebook like how friends mapping is done on Facebook, design a web-based game that allows 4 people to play poker, etc. They are interesting, and in this, the interviewer can ask about scalability aspect.

Now comes a question to our mind: how would you design google search engine in 10-15 minutes? Well, the answer is you cannot. It took many days, if not years, by a group of smart engineers to design google search engine. The interviewer is expecting a higher-level architecture of the system that can address the given use cases and constraints of the problem in hand. There is no single right solution. The same problem can be solved in a number of ways. The most important thing is that you should be able to justify your solution.

## System Design Process

Let us look into a 5-step approach for solving system design problems:

- 1. Use Cases Generation
- 2. Constraints and Analysis
- 3. Basic Design
- 4. Bottlenecks
- 5. Scalability

## Use Cases

Just like algorithm design problems, the system design questions are also most likely weakly defined. There is so much information that is missing, and without this, the design is impossible. So the first thing in the design process is to gather all the possible use cases. You should ask questions to the interviewer to find the use case of the system. The interviewer wants to see your **requirement gathering capability**. Same as algorithm questions, never assume things that are not stated.

## Constraints and Analysis

This is the step in which you will define various constraints of the system and then analyse them. Your system design will depend on the analysis that you do in this step. In this step, you need to find answers to questions like: How many users will be using the system? What kind of data are we going to store? Etc.

## Basic Design

In this step, you will design the most basic design of the system. Draw your main components and make connections between them. In this step, you need to design a system with the supposition that there is no memory limitation and all data can fit in one single machine. You should be able to justify your idea. In this step, you need to handle all the use-cases.

## Bottlenecks Analysis

In this step, you will find one or more bottlenecks on the basic design you had proposed. The “Scalability Theory” given below will help to identify the bottlenecks. You need to know the below theory which experts had developed over time. In this step, you will consider how much data your proposed system can handle, memory limitations, etc.

## Scalability

In this step, you will remove all the bottlenecks of the system, and you are done. There may be multiple iterations between “Bottlenecks analysis” and “Scalability” until we reach our final solution. We will be reading various concepts like vertical scaling, horizontal scaling, load balancer, redundancy, and caching in this chapter. “Scalability Theory” given below will help you to understand these concepts.

## Scalability Theory

In this section, we will be designing a generic web server, which will be handling a large number of requests. You can imagine it as some sort of website like Facebook, in which a large number of users are accessing it.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_637_0.png)

## Vertical scaling

Vertical scaling means that you scale by adding more resources (higher speed CPU, more RAM, etc.) to your existing machine.

Vertical scaling has its own limit; it can help you to handle more load, but until its limit is reached, then we have to go for horizontal scaling.

## Horizontal scaling

Horizontal scaling means that you scale by adding more machines to your pool of resources.

Distribute the request by distributing the request among more than one web server. In doing this, we need to have a load balancer, which will distribute the request among the servers.

## Load Balancer (Application layer)

Load balancer has to decide which server should serve the next request. So distributing the load can be made using different strategies:

- 1. Round Robin: Round robin is the way of distributing requests in a sequential fashion. The request is sent to server 1, then the next request is sent to server 2, and so on until we reach the end of the server list. Then, when we reach the end, it is sent again to server 1. Round robin has a problem that a server, which is already busy, may get another request. Round robin also has a problem with sticky sessions. We want that a request be sent to the same server the next time.
- 2. Another approach is to select a server corresponding to the hash value of the data. Find the hash value of the data, mod the hash value by the number of servers. Assign the job to the machine whose value we got after mod. The sticky session problem is already solved in the hash value approach. However, the problem of uneven load distribution is there; it is possible to have more load sent to a server that is already busy.
- 3. Maybe the load balancer knows how much load each server has or how busy each server is. Moreover, it will send the next request to the least busy server.
- 4. The server can be a specialized one serving images, some serving video, and some serving other data.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_638_0.png)

## Problems of Load Balancing

Consider a customer who had selected some items in his buy cart on Amazon. When he selects another item, it should be added to the same cart, so it should be sent to the same server. In addition, the user profile that is saved to one server, and if the user request reaches the other server, his profile will be empty; this is also not a good idea.

This problem can be solved by making the load balancer decide that a particular user request would always go to the same server. The user profile and cart details should be saved in some database.

**Sticky session:** Same sessions should be sent to the same server. How to get this done? The first approach is that we store the IP address returned by load balancing into a cookie and then use this IP address in subsequent requests. However, this reveals the IP address of the server to the world, which we do not want. Therefore, another solution is that we use some session ID that is a number that the load balancer knows belongs to which server. By this, we are preventing our servers from being exposed to the outer world and preventing them from being attacked.

## Load Balancer (Database layer)

- 1. The most basic approach is **Round Robin**. Data is distributed in a circular fashion. First, data go to the first database, the second will go to the second database, and so on. Each database server has an equal load. However, it has a disadvantage that the data lookup is complex, and it needs a large lookup table.
- 2. Another approach is to divide the data in such a way that all the data will go to the first machine until it reaches its maximum capacity. When maximum capacity is reached, data goes to the second machine, and so on. This approach has the advantage that only the required number of machines is used. However, it has a disadvantage that the data lookup is complex, and it needs a large lookup table.
- 3. Another approach is to select a database corresponding to the hash value of the data. Find the hash value of the data. Mod the hash value by the number of databases. The data are then stored in the database value we got after modulus. For hash value approach, we do not require any lookup table. We can find the database storing the data by finding the hash value. However, the problem of uneven distribution of data is there,
