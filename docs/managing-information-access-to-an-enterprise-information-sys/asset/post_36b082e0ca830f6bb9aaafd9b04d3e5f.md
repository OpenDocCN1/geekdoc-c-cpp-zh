
There are other use cases that exist for the business which involve:

- The matching of customer profile to stock performance, which is an interaction within only the Internet Trading System, where the stock analysis information is checked against the customer's profile.
- The failure to place an order with the brokerage system, and the recovery procedures that are activated. This includes the crediting of the customer's bank account and a notification of the failure to purchase shares.

There are numerous other business use cases in this scenario that we do not cover. Many of these are related with exceptions, recovery, and extrapolating each use case where appropriate.

### 3.1.3 Business requirements

The ITSO Trading Firm requires that the customer has easy-to-use, responsive, and customizable interactions with the Internet Trading System. The solution provided should be an on demand operating environment that enables the company to adapt to changes, as well as be ready for growth, scalable, and resilient.

The solution should contain components to allow different departments of the business to take advantage of the solution. These components also enable the software to be moved to different environments or even isolated if necessary. The solution must be standards-based, where a mature and robust enough standard exists. The solution should be keen in allowing for the use of proposed specifications that will soon be standards or are going through the review processes.

ITSO Trading Firm would like to use proven technology within the solution, with the capability of high volume throughput and high availability. The interaction and processes need to be secure and configurable. Security is a major requirement in this scenario, and each phase of the process needs to be secure. The firm would prefer a single sign-on solution.

The transactions by customers should be resilient. They should still be possible even if parts of an external or remote service is unavailable for a short period of time.

ITSO Trading Firm requires that the solution can support multiple stock analysis companies. They would like to be able to decide on an analysis based on a criteria to be determined and choose which company's service that they will use.

Table 3-1 consists of the firm's key business requirements and the description of some of the attributes that are required to meet the requirements.

### Table 3-1 Key Requirements

| Requirement | Description |
|---|---|
| Flexible | Componentized and configurable |
| Secure | Authentication and authorization, single sign-on, and encryption |
| Resilient | High availability, redundancy, and compensation |
| Multiple service providers | Allow for multiple quote stock analysis service providers |

### 3.1.4 Technology requirements

One major requirement for ITSO Trading Firm is that the solution has a service oriented architecture (SOA), which provides the ability to link different services on demand. (For an overview of SOA components, see 2.2.3, “Components and SOA” on page 33.)

Although SOA de-couples the system to an extent, we want to emphasize that our EIS connectivity services should be available as components in the infrastructure. There should be EIS connectivity services available and easily used or pluggable into different systems.

The solution should be configurable at deploy time and run time. Activities and processes should be context sensitive with the ability to execute or route processes based on the criteria found in the context data.

Because the brokerage firm is at a remote location, the solution should allow for the broker firm to be remote. ITSO Trading Firm will be using their in-house remote broker system. The solution should consider using guaranteed messaging to alleviate any time-out or synchronization issues that may arise.

There should be multiple quote and stock analysis providers for resiliency, business flexibility, and competitiveness. These features should be available as a service and be interchangeable.

Managers and analysts would like the ability to manage business processes and view reports. Services and process management should be easy and configurable. The application processes should be manageable and some monitoring should be available.

Security involving authentication and authorization is paramount. Encryption of the data transmitted during order requests is highly desirable. The use of single sign-on mechanism using a directory service is requested.

## 3.2 Logical design

We decided to use a series of business processes in a component design with layered services for the business workflow, the system processes, and the EIS components. The critical business processes represent a set of grouped services to form a logical unit of work. The system processes provide a virtual or logical enterprise service bus feature where routing, domain data transformation, and context based execution can occur.

Figure 3-5 shows the logical design of our services and the EIS systems they use for their processes.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_86_0.png)

Figure 3-5 Logical high-level services view

The Web Site Portal interacts with the firm's Trading Services, which use other business services to complete the request. The Broker Service provides the option to buy or sell shares and uses the Broker EIS. The Trader Service provides access to the Trader Application EIS, which contains data that is related to trading stocks. The Stock Analysis Service retrieves the stock information that is required from the Stock Quote EIS.

### 3.2.1 High-level design views

This section describes the logical high-level system view showing the components and enterprise applications involved. It gives a high-level view of the processes that make up the business functionality of the system and then looks at the services that are provided in the system.

### System view

We decided to go with a component design with layered services for the business workflow, the system processes, and the EIS components. Figure 3-6 shows the logical design of our components and how they interact with each other. There is a system process that provides for context-based requests and a facade into the EIS components.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_87_0.png)

Figure 3-6 Logical high-level system components view

The Critical Business Process is where the business-centric activities occur. The Internet Trading process is the main process in the system. It coordinates the activities for the buy shares scenario. The Stock Broker process handles the task of sending a request to purchase the shares and any other business needs required during the request. The Stock Analysis process validates and retrieves the stock information and decides which provider it will use.

The EIS System Process uses context information found in the request to use the appropriate EIS component, including information such as the version of the back-end system that it should use.

The EIS Component provides connectivity to the EIS system or repository.

Figure 3-7 shows the logical components and interaction mechanisms in the system.

![](img/5b2c9dea5bc3d31d7583d88aca94b088_88_0.png)

Figure 3-7 Logical high-level interaction view

In the system, the major logical components are presentation, business processes, and services as well as the EIS connectivity services which are the back-end data sources.

The presentation layer could be developed using Struts, JSP, or JavaServer Faces. The business process and services layer are Business Process Execution Language for Web Services (BPEL) processes that are integrated with the appropriate bindings for the service calls. The EIS connectivity services logical component includes J2C resource adapters and WebSphere Business Integration Adapters. These components are exposed using different mechanisms which include session beans and BPEL processes.

### Process view

There are three main processes available from a logical perspective: Internet Trading, Stock Broker, and Stock Analysis processes.

The Internet Trading process is the main process that handles the business flows. It receives a request from a customer to trade shares, validates the request, and retrieves the stock analysis information. It then debits the customers account and sends a trade shares request.

The Stock Broker process receives a request, validates the request, performs the appropriate buy or sell activity, and then forwards the request to the EIS.

The Stock Analysis process retrieves the stock information and performs some auditing functionality.

You can find a business process overview that shows the overall process and inter-dependencies for this scenario in 3.2.2, “Business process scenario” on page 75. You can find a thorough and detailed explanation of the process and its implementation in Chapter 9, “Integration into business processes” on page 241.

### Services view

For information about how to design and implement this view, see 2.2.3, “Components and SOA” on page 33.

There are several services available within the system. These are logical services, mainly from a business perspective. Figure 3-8 on page 75 shows the business services that are included in the system. All of these services are represented by a BPEL process.
