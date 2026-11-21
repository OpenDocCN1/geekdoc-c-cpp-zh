
## 12.3 Business Model of Mobile Computing Environment

Mobile business is a young promising industry created by the emergence of wireless data networks. The mobile business model consists of technology, application, network, services, regulation, and end users, which is illustrated in Figure 12.13 [3].

At the center of the mobile business world are users who have mobility-related needs. In order to fulfill their needs, the necessary and complementary supporting blocks that are required are as follows:

- Technology: This provides hardware and software infrastructure to end users for accessing mobile services. The primary actors in this area are device manufacturers and network equipment vendors. The secondary actors are device retailers, component makers, and operating system and micro-browser providers.
- Services: Users can access the content and application via their mobile devices. The primary actors of this domain are content and application providers.
- Communication: This provides communication service to end users, which enables access to mobile services. The primary actors are mobile network service providers and Internet service providers.
- User needs: The demands of end users or consumers are most important because ultimately they determine the success or failure of mobile businesses.
- Regulation contexts: They do not participate directly in the services but have a huge influence on other players. Players in this area include government, regulation authorities, and standardization groups [11].

![](img/d3b5170e189cada47beca3ef7379bd74_320_0.png)

FIGURE 12.13 Business framework for mobile computing. (From Durkee, D., Queue, 8(4), 20, 2010.)

## 12.4 Cooperation among Service Providers

To enhance resource utilization and improve the performance of mobile applications, MCC is used. In the MCC environment (as represented in Figure 12.14), the service provider creates the resource pool cooperatively to support mobile applications [2]. To use the resource pool, an admission control mechanism is used for an optimization formula for an optimal decision, and consequently an optimal revenue-sharing model is introduced to share revenue among service providers. Here also a coalitional game model is developed.

### 12.4.1 Model of Mobile Cloud Computing

There is a set of areas (i.e., coverage areas of wireless access points) denoted by [A] = {1, ..., A}, where A is the total number of areas in an MCC environment. A set of access points is denoted by [B] = {1, ..., B}, where B is the total number of access points. The availability of an access point b ∈ [B] to users in area a ∈ [A] is denoted by α_{a,b}, where α_{a,b} = 1 if users in area a can connect and use bandwidth from access point b, and α_{a,b} = 0, otherwise. There are P mobile applications offered in this MCC environment, and the set of mobile applications is denoted by [P] = {1, ..., P}. A set of data centers is denoted by [D] = {1, ..., D}, where D is the total number of data centers. The accessibility of a data center by a user using a mobile application is denoted by β_{d,a,p}, where β_{d,a,p} = 1 if users in area a ∈ [A] using application p ∈ [P] can run remote computing modules on a server in the data center d ∈ [D], and β_{d,a,p} = 0 otherwise. In an MCC environment, as shown in Figure 12.14, N represents the set of number of mobile CSPs, K_{s}^{N} represents the reserve bandwidth of provider s ∈ N at access point b; K_{s}^{N} represents the number of servers reserved by the provider s at data center d; and R_{p,s}^{d} is the required per instance of application p.

![](img/d3b5170e189cada47beca3ef7379bd74_321_0.png)

FIGURE 12.14 Mobile cloud computing model. (From Niyato, D. et al., Game theoretic modeling of cooperation among service providers in mobile cloud computing environments, Wireless Communications and Networking Conference, 2012, pp. 3128–3133.)

### 12.4.2 Model of Resource Pool

Multiple providers cooperate and create a resource pool to increase the amount of available resources. It is logically composed of reserved bandwidth from access points and servers in data centers to support mobile applications. Let \( S \subseteq N \) denote a set of providers, that is, coalition cooperating to create a resource pool. \( K_b^{low}(S) \) and \( K_d^{up}(S) \) are the total reserved bandwidth and the total number of reserved servers at access point b and data center d in the given coalition S, respectively. The equations are given by [3]

\( K_b^{low}(S) = \sum_{s \in S} K_{b,s}^{low} \text{ and } K_d^{up}(S) = \sum_{s \in S} K_{d,s}^{up} \)

The revenue obtained from a resource pool is aggregated for all cooperative providers in a coalition. A couple of issues arise with the coalition among providers to create a resource pool. First, the revenue obtained from a resource pool must be shared among cooperative providers. Second, the providers have to decide the strategy of contribution to a resource pool, that is, to expand their capacity to gain higher profit or not.

## 12.5 Weblet-Based Mobile Cloud Computing Model

Cloud is the most promising service model for mobile devices. In MCC, the mobile device can perform its operations on the cloud. The weblet-based model has addressed the economic service provisioned for mobile cloud services [9].

In the weblet-based MCC, a service node manages loading and unloading of virtual images. A single service node handles one weblet at a time: either a transferred weblet request from an existing mobile cloud service domain or a new migrated request from the mobile device pool. Each virtual image can hold one weblet at a time. Service nodes handle three types of service requests, as shown in Figure 12.15:

1. New weblet transfer. A new weblet migration request is received or transferred from a mobile device or from other mobile cloud service provisioning domains.
2. Intradomain transfer. An existing weblet is transferred from one service node to another one within the same domain.
3. Interdomain transfer. A weblet is transferred from the current mobile cloud service provisioning domain to another.

In the weblet-based mobile cloud service model [9], the cloud provides a large number of virtual images, though in reality the number is restricted to the cloud hardware configuration capacity. One virtual image is assigned to one CPU, and the CPU only handles one weblet at a time. This economic MCC model consists of three types of weblet migrations. These migrations are differentiated based on their economic gains in which an intra-domain weblet transfer usually generates higher economic gain than new weblet migration. The interdomain transfer migration means loss of revenue. Besides the economic gain, the economic MCC model needs to consider the cost due to occupation of CPUs. The model also has to consider the trade-off between the battery consumptions of mobile devices and the cloud service usage expenses. Thus, the total economic gain is determined considering all conditions.

![](img/d3b5170e189cada47beca3ef7379bd74_323_0.png)

FIGURE 12.15 Weblet-based mobile cloud computing architecture. (From Huang, D. et al., Mobilecloud: A secure mobile cloud framework for pervasive mobile computing and communication, Proceedings of Fifth IEEE International Symposium on Service-Oriented System Engineering, 2010)

## 12.6 Mobile Cloud Service Insurance Brokerage

Mobile cloud insurance is a positive move toward risk management, which guarantees financial compensation for specific potential failures or downtime on the part of MCC service providers such as mobile network service providers or CSPs or application service providers. Mobile cloud service insurance is a novel approach presently used for mobile cloud brokerage [14]. In the mobile cloud service domain, an acceptable standard for QoS and quality of experience (QoE) must be maintained for subscribed services at the desired level. The performance measurement parameters of those mobile cloud services depend on the fulfillment of the customers’ pre-approved QoS [15–24]. Variations in the QoS from that mentioned in the SLA result in the dissatisfaction of mobile cloud users. In the business environment of mobile cloud guaranteeing the runtime, QoS and QoE are essential for customer relationship management and retaining the potential customer pool. Sometimes, additional cost may be needed beyond the budget to maintain the desired level of quality. A consumer-level categorization is also required due to the limitation of resources and other runtime fault management. By this customer-level classification process, the service
