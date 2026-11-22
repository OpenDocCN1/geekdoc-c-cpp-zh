
- High information volume and/or frequency—The information process and information collection into which the information is delivered must be able to meet the volume/frequency of the incoming information.

### Solution

Deliver and store a reference to the entry, which includes the location for its information collection and the identifier of the entry within it.

Receive the data from the source and store it, including references to the source INFORMATION NODE. Perform a first pass on the data as close to its source as possible with an aim to cleanse and add context to it. Then pass the data to a centralized information collection where information processes can build up the big picture.

### Consequences

### Benefits:

- High volume and high frequency information can be recorded, forwarded, and collected where it can be utilized by other applications.

### Liabilities:

- Information will be limited by what the sensor or other device can record. Certain types of devices are susceptible to “noise,” in which case such noise will be forwarded and stored as well as legitimate information. This may have significant consequences when other applications attempt to use the information.

### Example Resolved

MCHS Trading establishes an INFORMATION NODE containing an INFORMATION COLLECTION to record the shipment’s bar-code information. The node is directly linked to the bar-code scanner application, which sends the information entries into the collection. Other applications such as the Shipping and Purchasing applications can now connect to this INFORMATION COLLECTION through other regular provisioning patterns.

### Known Uses

Initial receipt of information coming from devices such as sensors, probes, and scanners utilize this pattern.

### Related Patterns

Deliver and store the information in a STAGING AREA (a cache) if the target is not consistently available. The CACHE PROVISIONING pattern can then be utilized by consuming applications when needed.

Where higher volumes of information preclude handling through a simple cache, an INFORMATION MIRROR STORE can be loaded via an INFORMATION BROKER.

## Cache Provisioning

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_217_0.png)

### Context

How is information supplied to an information process?

### Problem

A critical information collection may occasionally be offline or not able to provide information fast enough for the consuming information processes.

How does a consuming information process continue to operate?

### Example

MCHS Trading's E-Shop application is responsible for capturing customer orders through the Internet. The E-Shop is expected to be available twenty-four hours per day, seven days a week (24/7) for customers to place their orders, but the applications handling the customer and product details required for the orders are offline at scheduled intervals to address daily processing requirements.

### Forces

- Information collections are not always available—The information collections from which the information is obtained are not accessible.
- Information values change over time—Any copies of information need to be kept synchronized with the master usage information collection.

### Solution

Keep a relevant subset of information for the consuming information processes in memory and refresh it as appropriate.

The area where the information is held in memory is called a cache. There are two approaches for provisioning the cache:

- 1. An additional information provisioning process pre-populates the cache with all of the information from the information collection and copies the latest values from the critical information collection into the cache as they become available. The consuming information processes access the cache whenever they want some information.
- 2. The consuming information process calls an information service. The information service checks to see if the requested information is in the cache. If it is (and has not been in the cache too long and become stale), this value is used; otherwise, the requested values are retrieved from the information collection. They are then placed in the cache and returned to the requester.

### Consequences

### Benefits:

- Continuous operational processing can be maintained.

### Liabilities:

- Information processes may not have current information available, if there is delay updating the cache.

### Example Resolved

The E-Shop application incorporates specific services that poll the customer and product INFORMATION COLLECTIONS at periodic intervals and stores the results in a local cache. When the E-Shop application fails to directly connect to its targeted INFORMATION COLLECTION, it triggers an alternate information process that provisions the calling information process from the cache.

### Known Uses

Cache provisioning is often used to speed up the access of slowly changing information, such as images for web pages or user profile attributes. The first time the information is requested, it is read from the information collection and added to the cache. It stays in the cache. The cache may be located in the web server, or further out in an edge-of-network server.

### Related Patterns

Where the volatility of information is low, utilize one of the collection-level provisioning patterns to populate local INFORMATION COLLECTIONS.

## Collection-Level Provisioning

It stands to reason that information stored in a remote information node will take longer to retrieve than information stored in the local information node. If the information is only needed on an ad hoc basis, or is changing rapidly, this increased latency is tolerable. However, if the same remote information is needed repeatedly, or needs extensive reformatting to consume it, or is not retained or managed appropriately for the local node's requirements, then it may be necessary to copy the information to a local information collection. This is the goal of the collection-level provisioning patterns shown in Table 4.15.

### Table 4.15 Collection-Level Provisioning Patterns Summary

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | SNAPSHOT PROVISIONING | A team needs its own copy of some information for analyzing or for experimenting with. | Schedule an information flow from each of the source information collections to transfer the information to an information collection that will contain the snapshot of information. |
| [Icon] | MIRRORING PROVISIONING | When a new information process is introduced, or updated, the reference information it requires is not always available at a suitable class of service. | Create new information collections for the information process and regularly provision them from other sources of information. |
| [Icon] | PEER PROVISIONING | An organization needs to keep the information in multiple master information collections synchronized. | Each time an information entry in any of the information collections changes, the updated information values are sent to the other collections. |
| [Icon] | EVENT-BASED PROVISIONING | An information process needs to keep track of when particular events occur, either locally or in other parts of the organization. | Collect together the events into a well-known information collection that the information process can access. |
| [Icon] | RECOVERY PROVISIONING | The infrastructure supporting an information collection may fail. How do we restore the information to the information supply chain? | Maintain an ongoing backup copy that is physically separate and secure. Ensure there is an alternative infrastructure to host the restored collection. |

## Snapshot Provisioning

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_219_0.png)

### Context

How is information supplied to an information process?

### Problem

A team needs its own copy of some information for analyzing or for experimenting with.

Often, this is for a specific project where the team wants to make experimental changes to aspects of the information to understand the effects. By using a copy, the team can perform the experiments without disrupting the existing business.
