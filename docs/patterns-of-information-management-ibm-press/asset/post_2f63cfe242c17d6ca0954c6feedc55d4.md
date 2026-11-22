
### Related Patterns

Information collections playing the hybrid usage are synchronized with other information collections using either the PEER PROVISIONING or the HIERARCHICAL INFORMATION SUPPLY CHAIN patterns.

### Sandbox Usage

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_310_0.png)

### Context

Information collections are storing information throughout the information supply chain. Some information collections will store the same type of information and need to be synchronized. You want to understand the best way to keep them synchronized. This is dependent on the behavior of the information processes using it.

### Problem

A group of related information processes used for a project needs to make experimental changes to the organization's information.

### Example

MCHS Trading would like to do some what-if analysis on the mix of products available through each channel. It wants a set of information collections that covers its customers, the products they buy, through which channel, and when. The Reporting Hub has this information but the structure of the data is not ideal for this type of analysis. In addition, MCHS Trading wants to make changes to some of this data to understand how changes in its product offerings could affect sales.

### Forces

When information is shared among multiple information processes, each information process is affected by the work of the others. While an information process is partway through a set of related updates, the affected information entries are typically locked so the other information processes do not see the partially completed changes. This works well for changes that take a few seconds. Anything longer than that needs an alternative approach.

### Solution

Commission and provision a set of information collections that is suited to support the needs of the project. During the project, the team is able to run the workloads and make the changes to the information as and when they need to. At the end of the project, these information collections are deleted.

Information collections that are provisioned for a specific experimental project are playing the sandbox usage. These information collections help to isolate the project's information processes, which may be creating fluctuating workloads, from the regular production workloads. See Figure 5.23. It is not possible to detect sandbox usages from the information services that access the information collection. These information services may include create, update, and delete operations as well as retrieve and may not look any different from master usage information services. It is the management policy associated with the information collection that determines that it is an information collection populated for experimental purposes for a specific project.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_311_0.png)

Figure 5.23 Sandbox usage information collection.

### Example Resolved

MCHS Trading uses SNAPSHOT PROVISIONING to create linked information collections to support this analysis project. The team is able to change the channels that products are available through and understand how these changes could affect sales based on the knowledge of the channels that its customers work on.

### Consequences

### Benefits:

- Creating dedicated information collections that are optimized to support a particular project will improve the efficiency of the project.

### Liabilities:

- Every copy of an information collection that is created and distributed adds to the cost of maintaining the information supply chain. Ideally, the availability of the sandbox should be time boxed so the information can be properly disposed of and the storage freed up once the project is complete.

### Known Uses

Sandbox information collections are often used for analytics such as data mining. They are also test data sets when testing new information processes and services.

### Related Patterns

SNAPSHOT PROVISIONING is often used to populate information collections acting as sandboxes.

INFORMATION MART, INFORMATION CUBE, and INFORMATION MINING STORE are specialized types of information nodes for hosting sandbox usage information collections.

### Scope of an Information Collection

Information collections are storing information throughout the information supply chain. The existence or absence of an information instance in a specific information collection will depend on the information processes that maintain it. For example, the E-Shop application only maintains details of customers who are registered for Internet shopping, whereas the Customer Hub has details of all of MCHS Trading's customers, irrespective of the channel they use.

When we are looking to provision a new information process with an information collection, or we want to synchronize the information between two information collections, it is important to understand the scope of the information instances within it, to ensure it is compatible.

There are three patterns shown in Table 5.6 that classify the scope of the information entries within an information collection.

Table 5.6 Information Collection Scope Patterns

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | COMPLETE SCOPE | An information process needs to perform an activity once for each instance of a particular subject area (such as a customer, product, order, invoice, shipment, etc.) that occurs within the information supply chain. | The information process needs to use an information collection that stores a single information entry for each instance of the subject area that occurs within the information supply chain. Such an information collection is said to have a complete scope. |
| ![Icon] | LOCAL SCOPE | The implementations of the information processes hosted within an information node assume they are in complete control of changes to the information they use. | Provide information collections within the information node for the sole use of its information processes. These information collections will then only have information entries that are created by the locally hosted information processes. These types of information collections are said to have a local scope. |
| ![Icon] | TRANSIENT SCOPE | An information node needs to provide temporary storage for information entries that are being continuously added and removed by the information processes. | Create an information collection to temporarily store the information entries in the information node. From time to time, the information entries stored in this information collection will change, and so we say this collection has transient scope. |

### Complete Scope

### Context

Information collections are storing information throughout the information supply chain. The existence or absence of an information instance in a specific information collection will depend on the information processes that maintain it. How do we classify the scope of the information entries within an information collection?

### Problem

An information process needs to perform an activity once for each instance of a particular subject area (such as customer, product, order, invoice, shipment, ...) that occurs within the information supply chain.

To do this, it needs a list of these instances.

### Example

MCHS Trading wants to send a letter to every one of its customers to advertise some special offers it has.

### Forces

In many organizations, it is common for information about the same subject area to be duplicated and distributed among multiple information collections. These information collections are used by different subsets of information processes and have become inconsistent over time. In these circumstances, without deliberate INFORMATION PROVISIONING, not all instances will appear in each of these information collections.

### Solution

Connect the information process to an information collection that stores a single information entry for each instance of the subject area that occurs within the information supply chain. Such an information collection is said to have a complete scope.

For example, for a collection of customers to have complete scope, it would include all customers for the organization.

Information collections with complete scope are very valuable in an information supply chain because they provide a place where information processes can work with a complete list of information entries for a subject area and they are an excellent place to distribute information from.

### Example Resolved

Customer information in MCHS Trading's original set of applications is located in information collections hosted in the E-Shop and Stores applications. However, each of these information collections has local scope—covering only the customers who used the particular channel. Of course, some customers used both channels, and will appear in both information collections. Others may only use the Mail-Shop channels, which means their details are buried in the orders they have made in the past. The result is that there is no easy way to generate a list of people to send the letter to.

MCHS Trading adds a new information node called Customer Hub. This information node is an INFORMATION ASSET HUB. Its responsibility is to maintain the authoritative source of customer details. As such, it hosts an information collection for customer details that has one entry for each of the individuals who has done at least one of the following:

- Registered on the E-Shop website
- Bought something through mail order or by calling the customer service number
- Registered for a store card

This information collection has complete scope and is suitable to act as the list of customers to receive the letter.
