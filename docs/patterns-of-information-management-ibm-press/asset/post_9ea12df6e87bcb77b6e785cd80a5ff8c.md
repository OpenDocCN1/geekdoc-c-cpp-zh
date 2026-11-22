
### Related Patterns

This pattern is used in the implementation of many of the INFORMATION PROVISIONING patterns that are implemented using INFORMATION FLOWS. It typically runs in an INFORMATION BROKER and has no interaction with information users.

If the information does not need transforming as it is passed to the destination information collection(s), consider the INFORMATION REPLICATION PROCESS.

## Information Relocation Process

### Context

An organization requires an information process to support the provisioning of information along an INFORMATION SUPPLY CHAIN.

### Problem

Information must be moved from one location to another.

The information needs transforming, enriching, or validating as part of the transfer.

### Example

When the Mail-Shop application is in the process of being decommissioned in favor of the new M-Shop application, details of the employees in the customer call center have to be moved to M-Shop when they transfer between the two applications. MCHS Trading wants to ensure that when an employee transfers over to M-Shop, he or she can no longer log in to Mail-Shop.

### Forces

- **Coordination of updates can be challenging**—It is difficult to coordinate the updating of information across multiple information nodes.

### Solution

Create a recoverable process that is able to read and delete information from the source location and write it to the target location.

Typically, this process runs in the source information node and moves (create in the new and then delete from the old) the information to an intermediary information node that supports distributed transactions. The information is then retrieved from the intermediary node, transformed, and stored in the target information node. Once it is in the target information node, it is removed from the intermediary.

The purpose of the intermediary is to safely remove it from the source information node to prevent any more updates to it until it is safely installed in the target information node. The intermediary can be used to stage any information reengineering or remediation that is required before the information can be added to the target node.

### Consequences

### Benefits:

- This type of process moves information from one part of the supply chain to another without duplicating information. It is also able to transform the information as it moves it.

### Liabilities:

- It is very hard to make sure all of the timing windows and failure scenarios are covered, particularly when the technology involved cannot be included in a two-phase commit (distributed transaction).

### Example Resolved

When an employee is ready to transfer over to M-Shop, his or her profile is removed from Mail-Shop and stored in a QUEUE MANAGER using an INFORMATION QUEUING PROCESS. The profile is immediately picked up from the queue manager, transformed, and inserted into M-Shop. The employee can now log on to M-Shop and his or her preferences will have been transferred over. The employee will no longer be able to log on to Mail-Shop.

### Known Uses

This type of process is used where information must move between two information collections without duplication.

### Related Patterns

The INFORMATION NODE UPGRADE solution uses the information relocation process to move information from the old version of the information node to the new one. The information relocation process uses a STAGED ROUTING INFORMATION FLOW. If information is to remain in the originating information node, consider either the INFORMATION REPLICATION PROCESS or the INFORMATION DEPLOYMENT PROCESS.

## Information Federation Process

### Context

An organization requires an information process to support the provisioning of information along an INFORMATION SUPPLY CHAIN.

### Problem

An information process needs up-to-date information that is stored in multiple information collections.

Due to either the volume of information, or the frequency it is updated, it is not practical to keep a local copy of the information.

### Example

The Customer-Care application needs to retrieve information about a product and its current stock level. The product details are available from the Product Hub application. The current stock level is available from the Shipping application.

### Forces

- Retrieval adds delay—Retrieving information from a remote system each time you use it introduces a delay and puts extra load on the system hosting the information.
- Availability of remote information varies—If remote information is not consistently available, work and decisions may be impacted.
- Local copies reduce delay, but require synchronization—Copying information so it is local to the processing reduces latency in retrieving information but adds a requirement to synchronize the copies.
- Information collections have differing structures and keys—Information is not stored in the same format in every information node and differences in keys may limit the ability to connect together.
- The information context varies—Information retrieved from one system may be needed to formulate the request to a subsequent system.

### Solution

Create an information process that is able to retrieve and combine information from multiple information collections on demand.

A TRIGGERING INFORMATION SERVICE initiates the information federation process. Once started, the information federation process makes calls to other information services to extract and assemble information from multiple information collections. It must be able to perform the following:

- Break the request into parts that each correspond to a request for information from a separate location.
- For each part request, use an information service to retrieve the required information.
- Transform and correlate the received information together.
- Return it to the requesting information process.

### Consequences

### Benefits:

The information federation process is able to combine information from different information collections together without creating copies of it. This is particularly important when the information collections are large or changing rapidly because maintaining copies of them would be expensive.

### Liabilities:

Retrieving information using federation is likely to be slower than working with a pre-joined and formatted local copy. Therefore, it is not suitable where there are a large number of requests for information on a fairly static collection.

### Example Resolved

The product availability process uses an information service to extract the product details and supplier information from the Product Hub application. It then retrieves the current stock levels from the Shipping application using another information service. The results are combined together to provide details of current stock levels and how long each supplier would need to get more.

### Known Uses

There are several of ways of approaches to implementing this pattern:

- Using federated database queries—The database is able to split up the query and push down parts of the request to other databases. It then combines the results to satisfy the original query.
- Using a composite service—The federation process runs on an INFORMATION BROKER. It is invoked via an INFORMATION SERVICE. It extracts information from service interfaces of various applications, combines the information, and returns the results to the caller.
- Using a local procedure—Implement the federation process on the local information node. This is useful when the retrieve information is also to be combined with local information.

### Related Patterns

The information federation process is the enabling capability in a VIRTUAL INFORMATION COLLECTION and SINGLE VIEW INFORMATION SUPPLY CHAIN. It can run in many types of information nodes but is most frequently found in INFORMATION BROKER nodes. Where information needs to be available locally, consider using the INFORMATION REPLICATION PROCESS. Where INFORMATION KEYS are not common, an INFORMATION DEPLOYMENT PROCESS that includes a LINK ENTRIES step should be utilized.

## Information Queuing Process

### Context

An organization requires an information process to support the provisioning of information along an INFORMATION SUPPLY CHAIN.

### Problem

Information must be reliably passed between two information nodes even though they are not always available at the same time.

This means they need to use an intermediary information node that is always available that they can use to act as a reliable place to put information and retrieve it later. This intermediary node must pass the information payloads to the destination in the same order that the source sent them and be careful not to lose any of them, or send them more than once.

### Example

New orders can be raised on the E-Shop at any time because its website is available twenty-four hours a day, seven days a week (24/7). The Shipping application needs 2 hours downtime each evening for backups and maintenance. What happens to orders from E-Shop when Shipping is down?

### Forces

- Information can arrive at any time—When some information nodes are available and others are not, information still needs to be processed.
- Information collections have differing structures.—Information is not stored in the same format in every information node.
- Issues in one node can impact others—A source information node must not hang when another information node is not available, or underperforming. Otherwise, a situation called sympathy-sickness occurs where an issue in one of the information nodes spreads to others. If a target information node is not available, the source information node will have to save the information payload and retry.
