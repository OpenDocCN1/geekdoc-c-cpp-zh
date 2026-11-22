
## Problem

An organization needs a consolidated real-time view of the activity relating to a business transaction that is dispersed among multiple information nodes.

Multiple information processes are performing a particular type of activity. These information processes are distributed across different information nodes. Each of these information nodes has a local information collection to document the progress of the work occurring locally. This information needs to be consolidated in some way so it can be located and retrieved in real time, often in the context of an information asset.

## Example

MCHS Trading's order-processing capability is dispersed among its E-Shop, Mail-Shop, Stores, Shipping, and Invoicing applications. How does MCHS Trading discover the status of a customer's order?

## Forces

- Applications have limited scope and coverage—An application contains information that represents the interests of a business function within an internal organizational unit.
- Real-time information sharing—Information about an activity piece of work needs to be shared in real time.
- Real-time decisions—Predictive analytics needs consolidated real-time information to provide recommendations as part of a business transaction.

## Solution

Create an information node where consolidated information activity records can be stored and then accessed in real time.

This type of information node is called an information activity hub. Within it are two types of information collections:

- An event information collection where each information entry is an INFORMATION EVENT that describes a change or action performed on behalf of an activity
- An activity information collection where each information entry is an INFORMATION ACTIVITY

The information activity hub has information services that enable information events to be received. The arrival of an information event causes a STATE DRIVEN PROCESS to start. It is responsible for storing the information event in a local information collection and updating the status of the related information activity. Together, the information collections and state driven process provide the current status and an audit trail of the activity.

Figure 5.57 shows the internals of the information activity hub.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_407_0.png)

### Figure 5.57 Schematic of an information activity hub.

The numbers on the diagram in Figure 5.57 refer to these notes:

- 1. The information collections in the information activity hub operate in pairs. One of the information collections contains information activities.
- 2. The second information collection in the pair contains information events.
- 3. The information collections are accessed by information services.
- 4. The information services offer the ability to retrieve the activity status of collections of events.
- 5. When a new event is received, it is processed by a triggering information service that initiates the correct state driven process for the corresponding activity.
- 6. The state driven process retrieves the appropriate information activity and determines the new state based on the event. It updates and stores the information activity and inserts the event into the information event collection.
- 7. For some state changes, the state driven process may trigger an additional information process.
- 8. This triggered information process may invoke information services to send alerts, or initiate some related processing.
- 9. The scheduler will periodically kick off an INFORMATION EVER-GREENING PROCESS.
- 10. The information ever-greening process is looking for information activities that have stalled, or are in unlikely states, or have missing information.
- 11. When activities have been completed for a while, they are archived.

## Consequences

### Benefits:

- The information activity hub may be used to provide a consolidated view of the organization's activity. It supports information processes that understand the significance of events occurring across multiple information nodes.
- It provides information services that support the current status of related activity that is occurring in distributed information nodes.
- It can detect when an event has not occurred—suggesting a silent failure.
- It can provide additional situational information relating to an information asset.
- It can be used as a source for distributing this information to other information nodes.

### Liabilities:

- The information activity hub takes additional storage and needs to be kept up to date with the latest activity from the original information nodes.
- When changes occur in the information nodes that are performing the business transaction, the information activity node may be affected because it may start to receive different events.

## Example Resolved

MCHS Trading deploys an information activity hub called Order-Tracking that is responsible for maintaining the state of the customers' orders as seen in Figure 5.58. It receives events from E-Shop, Mail-Shop, Stores, Shipping, Invoicing, and Re-Stocking. It is used by the Customer-Care system for discovering the status of orders. It also feeds the Reporting Hub.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_409_0.png)

### Figure 5.58 Order tracking using an information activity hub.

## Known Uses

This type of information node is a useful supplementary store to a Master Data Management (MDM) hub (INFORMATION ASSET HUB) because it keeps volatile information that is related to the information asset in a form that can be accessed in real time. The information activity hub may be hosted on the same physical server as the information asset hub, if the performance load allows—otherwise, they may be deployed separately.

## Related Patterns

The information activity hub and the INFORMATION ASSET HUB often act as key frontline nodes for a SINGLE VIEW INFORMATION SUPPLY CHAIN.

The INFORMATION ACTIVITY pattern describes the characteristics of information that describes a business activity. The DISTRIBUTED ACTIVITY STATUS pattern uses an information activity hub.

## Big Data Information Processing Nodes

The information nodes shown in Table 5.24 are specialized to handle very large quantities of information. Their information collections are so large that the information processes they host need to be specialized to handle the volume of information, variety of information, and/or velocity of information.

### Table 5.24 Information Node Patterns—Big Data Information Processing

| Icon | Pattern Name | Problem | Solution |
|:---|:---|:---|:---|
| [Icon] | INFORMATION WAREHOUSE | What is an appropriate infrastructure to host a complete picture of the enterprise with a historical perspective? | Create a set of linked information collections that supports the full scope of the information that is required by the organization to know the full scope of its operations. |
| [Icon] | MAP-REDUCE NODE | An organization wants to perform analytics over a large collection of unstructured files. | Use an information node that supports distributed map-reduce processing on a file system. |
| [Icon] | STREAMING ANALYTICS NODE | How do you introduce data from real-time monitors and sensor devices into the information supply chain? | Use streaming technology to collect and collate data from various monitoring devices and publish summaries of this data into the information supply chain. |

## Information Warehouse

### Context

An organization needs to understand what the state of its business is and how it is changing over time. This is necessary to improve the performance of the business, understand the history and context of specific events, and meet regulatory requirements.

### Problem

What is an appropriate infrastructure to host a complete picture of the enterprise with a historical perspective?

### Example

MCHS Trading needs a historical record of its customers and the products they are buying. This is to enable it to understand the trends in its business. For example, which products are selling well and which are in decline? This helps MCHS Trading plan new product offerings.

### Forces

- Change is inevitable—Any historical record needs to take into account that structures change. This could be a reorganization of the organization, acquisition, or expansion of the scope of the business; changing priorities; and markets affecting what data are
