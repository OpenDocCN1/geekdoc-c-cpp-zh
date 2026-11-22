
| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | INFORMATION QUEUING PROCESS | Information must be reliably passed between two information nodes even though they are not always available at the same time. | Use a recoverable queue to store the information and pass it on to the downstream information node. |
| [Icon] | INFORMATION BROADCASTING PROCESS | Information must be broadcast to a varying group of information nodes. | Use a recoverable publish/subscribe mechanism to provide a topic that source information nodes can post to and other information nodes can subscribe to. |
| [Icon] | INFORMATION SUMMARIZING PROCESS | Keeping the fine-grained detailed information created by the operational systems uses a lot of storage for the value it delivers. | Summarize the important information into a new information collection, enabling the fine-grained detail to be archived or deleted. |
| [Icon] | INFORMATION SCAVENGING PROCESS | What is the appropriate approach to introduce information extracted from a huge corpus of unstructured information? | Use text analytics to extract facts from the corpus of unstructured information and store them in an information collection that can feed the information supply chain. |

## Information Replication Process

### Context

An organization requires an information process to support the provisioning of information along an INFORMATION SUPPLY CHAIN.

### Problem

An exact copy of an information collection needs to be maintained.

This copy is kept in a different information collection, which may be on the same information node or a different one.

Reasons for creating this copy include the following:

- For use as a backup in case a system error or loss of facility destroys the original information collection
- To bring the information closer to one or more information processes that need reliable, high-speed access to the information.

### Example

The information collections stored in the Customer Hub need to be copied to a set of information collections located in MCHS Trading's disaster recovery facility.

### Forces

- Retrieval adds delay—Retrieving information from a remote system each time you use it introduces a delay and puts extra load on the system hosting the information.
- Local copies reduce delay, but require synchronization—Copying information so it is local to the processing reduces latency in retrieving information but adds a requirement to synchronize the copies.
- Transfer of information may be interrupted—Network and system failures may interfere with the transfer of information. These disruptions must be recovered from once the failing components have been recovered.

### Solution

Create a process that is monitoring changes to the information collection and replicating them to the copy.

The process of replicating an information collection can be thought of in two parts. First, there is the initial load. This is where the existing contents of the information collection are copied into the replica information collection. Then there is the ongoing trickle feed of updates that must be copied across to keep the replica synchronized with the original. This requires the following:

- A mechanism for monitoring for updates in the original information collection. For example, using a database trigger, or even better, monitoring the transaction log of the database. These are examples of INFORMATION CHANGE TRIGGERS.
- The ability to extract the information values that have changed.
- An information flow to move the information values to the replica information collection(s).

### Consequences

### Benefits:

- This information process provides a simple mechanism for maintaining an exact copy of an information collection.

### Liabilities:

- Inevitably there is some latency introduced by the replication process.
- The information replication process may impact the performance of the information node where the original information collection resides. However, this impact is likely to be lower than having remote information processes access it directly.
- The replica information collection should have REFERENCE USAGE or SANDBOX USAGE because changes to it are not reflected back into the original copy.

### Example Resolved

A replication process is set up to monitor changes to the Customer Hub information collections and then sends them to the disaster recovery site.

### Known Uses

Replication can be used for many purposes. There is the disaster recovery scenario as described in the example. It may also be used to replicate code tables or other types of reference data to systems on different premises or in different countries.

### Related Patterns

Consider the INFORMATION DEPLOYMENT PROCESS where information needs to be transformed, or filtered, before it is added to the downstream information collection. A replication process initiates a simple INFORMATION FLOW pattern.

## Information Deployment Process

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_535_0.png)

### Context

An organization requires an information process to support the provisioning of information along an INFORMATION SUPPLY CHAIN.

### Problem

Information must be proactively transformed and either (1) introduced into the information supply chain or (2) copied between two or more information collections within the information supply chain.

### Example

When new products are defined in the Product Hub application, they need to be distributed to MCHS Trading's order-processing applications and the Reporting Hub.

### Forces

- Retrieval adds delay—Retrieving information from a remote system each time you use it introduces a delay and puts extra load on the system hosting the information.
- Local copies reduce delay, but require synchronization—Copying information so it is local to the processing reduces latency in retrieving information but adds a requirement to synchronize the copies.
- Information collections have differing structures—The structure of the information that needs to be deployed is not necessarily the same as the destination(s).
- Quality may be an issue—The level of quality of the information may not be sufficient for the destination information collection(s).
- Not all information is needed—A destination might only need a subset of the information that is available.

### Solution

Create a process that is able to extract the required information, perform any necessary reengineering on it, and send it to the destination information collection(s).

This process is implemented using the following steps:

- The information to be deployed is copied into some form of staging area.
- Working from the staging area, it performs the following types of INFORMATION REENGINEERING STEPS where required:
  - 1. STANDARDIZE DATA—For the complex structures such as addresses
  - 2. VALIDATE DATA—Using lookups to ensure values conform to known values
  - 3. ENRICH DATA—To add values that are missing
  - 4. RESTRUCTURE DATA—To modify the structure of the information to match the destination
- Finally, the reengineered information is saved into the destination.

### Consequences

### Benefits:

- The information deployment process provides the mechanism to provide information to new processes by transforming it and placing it in a more convenient location.

### Liabilities:

- This process has created one or more copies of the information. These copies need to be managed in an appropriate manner. This includes updating it at appropriate points and deleting it when it is no longer needed.

### Example Resolved

See Figure 7.13. Product details in the Product Hub application include details of the channels through which the product will be sold. There is a STAGING AREA for each of the applications that will receive product details. When the Product Hub application has new product information to distribute, it pushes a copy of it into the appropriate staging areas. There is an integration job dedicated to each of the staging topics. When product details are added into a topic, it triggers the integration job to transform and deliver them to the appropriate application.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_537_0.png)

Figure 7.13 Deploying new product details.

Note: In this example, the Product Hub application supplies information that is sufficient quality that it only needs to be restructured for the target application.

### Known Uses

This is the most common process that is used to flow information between nodes in the information supply chain—primarily because it is the most versatile and caters for the differences in the information support offered by each information node. The typical implementation of the integration job is an extract, transform, load (ETL) process. However, it may be performed by an extract, load, transform (ELT) process.
