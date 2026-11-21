
![](img/d3b5170e189cada47beca3ef7379bd74_66_0.png)

FIGURE 2.8 Different types of cloud deployment scenarios.

- Assures suitable use of resources because customers only pay for the services they need.
- Widely spread availability irrespective of geographical area.
- Public cloud empowers workers and enables them to be productive even outside the office. The SaaS model makes sure that while delivering the flexibility of application software on the cloud, corporations save on IT expenditures.

The disadvantages include the following:

- Variety of applications, such as Microsoft–Amazon incompatibility
- Security issue

## 2.7.2 Private Cloud

A private cloud is a network of all services or a data center that stores hosted services for a restricted number of people [16]. When public cloud resources are used by a service provider to create a private cloud, it is called a virtual private cloud. Whether it is a private or public cloud, the objective of cloud computing is to provide scalable and easy-to-access computing resources and IT services.

## 2.7.3 Hybrid Cloud

Sometimes, it may happen that private clouds run out of capacity. To overcome this problem, hybrid cloud is introduced [12–16]. It is an integration of two or more clouds that remain distinctive entities but are bound together. The benefits and shortcomings of different types of cloud are presented in Figure 2.9.

![](img/d3b5170e189cada47beca3ef7379bd74_67_0.png)

FIGURE 2.9 Different types of cloud advantages and disadvantages.

## 2.7.4 Public Cloud versus Private Cloud

Rationale for private cloud:

- Service-level agreements are required for reliability and real-time performance.
- Security and privacy of valuable data are huge issues.
- Cost savings of shared model achieved.
- Prospective for vendor lock-in.

## 2.8 Issues of Cloud Computing

### 2.8.1 Scheduling

In the cloud environment, different types of job-scheduling algorithms are applied with suitable modification. The main aim of a job-scheduling algorithm is to improve the performance and quality of service and, at the same time, maintain the efficiency and fairness among jobs as well as reduce the execution cost [17]. Traditional job-scheduling algorithms cannot provide scheduling in the cloud environment. Job-scheduling algorithms in cloud computing can be categorized into two main classes [17]:

- 1. Batch-mode heuristic algorithms
- 2. Online-mode heuristic algorithms

![](img/d3b5170e189cada47beca3ef7379bd74_68_0.png)

FIGURE 2.10 Architecture of job-scheduling system.

In batch-mode heuristic scheduling, jobs are collected when they arrive in the system. The scheduling algorithm starts working after a fixed amount of time, such as a Round Robin algorithm. In online-mode heuristic algorithms, jobs are scheduled individually as soon as they arrive in the system. Online-mode algorithms are more suitable for a cloud environment because of the cloud environment's heterogeneity and varying processor speed, such as the Most Fit Task scheduling algorithm.

Figure 2.10 shows the middle layer architecture of a job-scheduling system, which performs cloud allocation in the case of underload and overload conditions. The process migration handles the overloading. The middle layer exists between the cloud and the client. The middle layer accepts requests coming from the users and analyzes the cloud servers. There are three main tasks performed by the middle layer [17]:

- 1. Perform the allocation of process and monitor the cloud server's capabilities
- 2. Process migration in overloading situations
- 3. User requests scheduling

## 2.9 Security and Trust

Security is a major issue in the field of cloud computing. Personal data of users are sensitive. Storing personal information inside the cloud requires high security to protect it from hackers. Moreover, protection is needed during data transmission to the cloud. Offloading is an important aspect of cloud computing. Most IT people are keen to offload their data to cloud in order to save the costs of storing data and to reduce the overloading of private servers. But still many people are unwilling to use offloading for fear of losing their confidential information. However, for secured communication, AAA (Authentication-Authorization-Accounting) is used and for data security, various encryption techniques are available, such as AES, 3DES, and Twofish.

Trust is certainly based on past experience; it is the firm belief in the reliability of others. We trust a system or person if that system or person behaves or works as we want. In the field of cloud computing, trust is an important parameter since interaction takes place over the network. There must be a trustworthy relationship between the cloud service provider and the cloud consumer. If there is a cloud manager, who maps the cloud consumer to the cloud service provider, then the cloud manager must also be trustworthy.

### 2.9.1 Types of Trust

### 2.9.1.1 Direct Trust

If one entity trusts another entity through direct association or communication, then this type of trust is called direct trust.

### 2.9.1.2 Indirect Trust

An entity can indirectly trust another based on the recommendations of others. If two entities are not directly associated to one another and know each other through a third entity, then this type of trust is called indirect trust [18]. Indirect trust is required when there has not been prior interaction between two entities. Hence, the trust value will be calculated based on observation and recommendation.

### 2.9.1.3 Hybrid Trust

Hybrid trust [18] is computed based on both direct and indirect trust. In a private cloud, all the services are provided exclusively to trusted consumers/users. Essentially, an organization’s data center delivers cloud computing services to clients who may or may not be in the premises. In contrast, public cloud services are consumed by those users/consumers who do not want to pay for the overhead cost of maintaining in-house infrastructures; rather, they prefer to pay the rent for using any other organization’s cloud infrastructure. The users of public cloud are by default treated as untrustworthy. In the case of hybrid cloud, the users get combined services of both the private and public cloud.

## 2.10 Energy Efficiency

Figure 2.11 shows the energy impact of a cloud-based system over the traditional system.

Migration from the traditional solution to a cloud-based solution directly affects energy consumption in the following three ways: servers, cooling, and network.

### 2.10.1 Reduction in Direct Energy

An IT company must have a redundancy policy to protect its data from losses or a redundant storage location, which requires more server installation. This, in turn, creates the necessity for more servers. It is common that most of the companies do not use these servers 24 × 7. Thus, these servers remain underutilized. But the amount of energy drawn by the servers is approximately the same whether they are in working mode or in idle mode. A cloud-based solution makes it possible to reduce energy consumption by aggregating the demand of global users. In this case, only those servers can be utilized properly.

| | Option 1: Traditional solution | Option 2: Cloud-based solution | Energy impact of the cloud |
|---|---|---|---|
| Servers | Large number of servers with low utilization and (often) suboptimal efficiency | Smaller number of cloud servers with high utilization and efficiency | ⬇ |
| Cooling | Inefficient, small-scale cooling without in-house professionals | Advanced, continuously optimized, and highly efficient cooling systems | ⬇ |
| Network | Significant network traffic | Small increase in network traffic | ▲ |

FIGURE 2.11 Energy saving by using cloud.

### 2.10.2 Reduction in Energy for Cooling Server

The energy consumed by a server produces heat in the location/building where the server is located. It increases the need for more powerful air-conditioning systems. Through significant R&D and innovative technologies, Google's data centers need just 0.13 W of cooling for each watt of direct power [19].

### 2.10.3 Increase in Energy Consumption for Increase in Network Traffic

Since communicating with the cloud is possible only through the Internet, network traffic is increased, causing additional energy consumption. But we can ignore this additional energy consumption because the aforementioned two points keep the cloud-based result a bit ahead of the traditional solution.

## 2.11 Interactivity, Real-Time Streaming

Interactivity is the communication process that takes place between human and computer software. In computer games, it is found that the gamer is always interacting with the game. This is a real-life example of interactivity. Database applications and other financial, engineering, and trading applications are also good examples of interactivity. All background applications are not interactive applications, since there is no need for user interaction with them. The most common interactive program is a web browser. When a person does an online transaction, the interactive application is the web browser. Cloud computing has
