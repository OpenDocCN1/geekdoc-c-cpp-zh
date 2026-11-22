
| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Icon Image] | VIRTUAL INFORMATION COLLECTION | Some related information needed by an information process is dispersed among a number of information collections hosted on different information nodes. | Create an information service to represent the desired collection of information and use information processes to obtain and maintain the distributed information whenever requests are made to the information service. |

More details of how these approaches work, where they are used, and the consequences of doing so are described in the following full pattern descriptions.

## Physical Information Collection

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_293_0.png)

### Context

An INFORMATION COLLECTION is hosted on an INFORMATION NODE. This means that the INFORMATION NODE is responsible for managing and protecting the information within the collection.

### Problem

The information hosted by an information node must be retained even if the information node is shut down and restarted.

### Example

The MCHS Trading E-Shop application has to manage details of many different customers and the orders they are making. This information must be preserved even if the E-Shop fails or is restarted for maintenance.

### Forces

- Even the best-run information node fails from time to time—When the information node fails, the information that it was working with will be lost if it is not written to persistent storage. Even if the information node does not fail, it needs to be shut down from time to time for maintenance. How should the information node preserve the information it is responsible for over a shutdown and restart? How should this preserved information be organized so it can be retrieved and maintained?
- Increasing requirements produce a complex information collection—An information supply chain is much easier to manage if there is a single place where information about a particular subject area is created, updated, and deleted. However, different information processes need different subsets of information. The more information processes use an information collection, the more complex each information entry within the information collection becomes and the bigger the impact of any change to the information collection.

### Solution

Provide persistent storage to the information node where the entire information collection can be stored.

The information collection and persistent storage are located within the boundaries of an information node. See Figure 5.14. Information processes located within the same information node use a LOCAL INFORMATION SERVICE to access the information. Information processes located in other information nodes use a REMOTE INFORMATION SERVICE to access the information collection.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_294_0.png)

Figure 5.14 Collocation of information collection and persistent storage in an information node.

### Consequences

### Benefits

- Persisting the information for a collection within the information node that hosts the information collection makes the responsibilities for managing the information very clear. Investments can be made that are in line with the value of the information and appropriate people in the organization can be made accountable for its proper management.

### Liabilities

- An organization will have many information nodes. With each information node persisting its own information collections, there will be inconsistencies in how the information is protected and managed, and potentially additional storage costs.

### Example Resolved

In the E-Shop application, the customer details, product details, and order details are persisted in a database as database tables. There is a root table for each of the collections and other tables holding supplementary information and relationships between the information collections, such as the relationship between an order and a customer.

### Known Uses

The majority of information collections are stored in the same information node in which they are managed. Sometimes, a group of information nodes will share a persistent storage service (such as a shared file system or database server) to simplify some of the operations tasks, such as backup and archiving. However, if the information nodes share information in this persisted store, then the persistent store should be considered as an information node in its own right because it is effectively providing an information service to the consuming information nodes. Ownership of the information collection is also moved to the persistent store and the original consuming information nodes are using remote information services to access the information collection.

This is illustrated in Figure 5.15. If a database server is providing a shared database to multiple applications, it is an information node and owns the information collections it stores (1). If the applications had their own independent database, stored on the same database server, then each has its own information collection and the database server is just part of the supporting infrastructure (2).

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_296_0.png)

The difference between the two scenarios is the point of control. In many organizations, the information node is the control point for ownership, investment, staffing, and change. Where information is shared, changes to the information must be coordinated between the consumers, but at the end of the day, it needs a single owner.

### Related Patterns

LOCAL PROVISIONING is based around the idea that all information processes located on an information node should have physical information collections so the information node can operate completely independently from other information nodes.

## Virtual Information Collection

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_296_1.png)

### Context

An organization has many information nodes, each hosting information collections.

### Problem

Some related information needed by an information process is dispersed among a number of information collections hosted on different information nodes.

This information needs to be gathered together, correlated, and presented to the information process in a usable form. Depending on the requirements for the information collection, there may be additional need for restructuring and standardization of the information from the different collections.

### Forces

- **Information processes are dispersed—**As with all distributed information situations, the question is, should the information be consolidated into a local information collection in advance of the information process's need, or should the information be pulled together on demand when the information process makes a request to an information service? This will depend on how much information is involved, how rapidly it is changing, how much transformation is needed, and the availability of the hosting information nodes.

- **Information processes have different requirements—**An information supply chain is much easier to manage if there is a single place where information about a particular subject area is created, updated, and deleted. However, different information processes need different subsets of information in different structures.

- **Sharing can increase semantic complexity—**As more information processes use a virtual information collection, there is greater need for clear semantic understanding of all information entries within the information collection and the relationships between those information entries.

### Example

The Shipping application is supporting three physical warehouses. The warehouses coordinate the distribution of goods and are located at strategic places to give MCHS Trading a fast and efficient distribution capability. Each warehouse runs its own stock management system that keeps track of local stock levels and coordinates orders and deliveries from its suppliers. The Shipping application is responsible for allocating the orders among the warehouses. It needs to know the stock levels in each warehouse to ensure it is making the best allocation. How does it know the stock levels of the items listed in an order when the stock levels are kept in the stock management systems located in each of the warehouses?

### Solution

Create an information service to represent the desired collection of information and use information processes to obtain and maintain the distributed information whenever requests are made to the information service.

This pattern is also known as a federated view. The caller of the top-level information service is unaware that the information collection is dispersed. The mechanism that pulls the information together is hidden behind the top-level information service.
