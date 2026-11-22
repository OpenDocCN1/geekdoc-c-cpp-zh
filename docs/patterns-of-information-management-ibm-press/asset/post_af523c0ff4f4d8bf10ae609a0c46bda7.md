
| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | UNIQUE ENTRIES | An organization does not want duplicate entries in an information collection. | Add a search function to the add() and update() operations to determine if the entry already exists in the information collection. |
| [Icon] | DEFERRED UPDATE | Changes need to happen to an information entry at a certain point in time. | Prepare the changes in the information collection and program them to become active at the required date and time. |
| [Icon] | SOFT DELETE | An entry is no longer needed operationally but must be kept for legal or reporting reasons. | Mark the entry as deleted so it no longer appears in normal operational queries. Keep the entry in the information collection, or move it to a separate information collection for the required retention period. |
| [Icon] | PROXY | Some of the values for an information entry are located in a remote information node. | Use an information service to retrieve the remote values whenever the entry is requested. |
| [Icon] | PROVENANCE | Where did the values from an information entry come from? | Record details of the originating source, provisioning mechanism, and time of creation or update with the entry. |
| [Icon] | HISTORICAL VALUES | What were the values of an information collection at a certain point in time in the past? | Keep all versions of the data and provide temporal queries to be able to access the values for any point in time. |
| [Icon] | RELATIONSHIPS | How are the groups and relationships between individuals, organizations, things, and events represented in the information supply chain? | Create relationship services and information collections to support different patterns of grouping and linking information entries together. |

## Summary of Information Entries

We have skipped very lightly over some of the information entry patterns. There are many more patterns in this area, and many have been covered in the numerous pattern languages around data persistence design.

The identity key patterns are one subgroup of patterns that we have paid special attention to. Getting the identity right for information instances that are distributed and copied into many information collections is not easy. It is not possible to have a global scheme for information keys because so many information nodes implement their own schemes. And so it is necessary to create mechanisms that correlate information keys together. The information key pattern group provides useful approaches for managing the correlation of information keys.

## Information Node Patterns

An information node provides an environment to host related INFORMATION PROCESSES and INFORMATION COLLECTIONS. In its simplest terms, an information node can be thought of as a server. However, in today’s world of high-powered and virtualized hardware, it is possible that

- More than one information node may reside on a single physical server.
- An information node may be distributed over multiple physical servers.

So it is hard to be too precise on exactly how an information node relates to the IT infrastructure. However, from an operational point of view, it is an identifiable “system,” “subsystem,” or “application” that can be stopped, started, and upgraded by the IT operations staff. It must be operational for its information processes and information collections to be available to the organization.

The information node patterns describe the capabilities of such a “server” with respect to the management of information. These patterns are used during the design of an information supply chain:

- When assessing an existing system to determine its potential role in the information supply chain. If there is a good match, the existing system’s characteristics are represented as an information node in the appropriate place in the information supply chain.
- When identifying new collections, because these new collections typically need an information node to host or support them.
- When designing the implementation of information provisioning, additional information nodes and information flows may be inserted to simplify the processing or to add resiliency to the information supply chain.

The information node patterns describe the different types of information nodes in an information supply chain. First, there is the overview pattern for an INFORMATION NODE that describes the basic characteristics of an information node. This is shown in Table 5.19. The rest of the patterns describe specialized types of information nodes, including the following:

- Business information nodes—For running information processes that directly support the organization’s INFORMATION WORKERS
- Integration information nodes—For moving information along an information supply chain
- Big data information processing nodes—For storing and managing large volumes of analysis information
- Analysis information nodes—Specialized nodes for analytics

These pattern descriptions also include suggestions for appropriate types of middleware (computer software that provides some level of capability beyond the basic computer operating system) to implement the information node. Middleware plays an important role in the success of an information supply chain. It simplifies the work to support resilience, quality, recoverability, scalability, and security of individual components such as information nodes and information flows, freeing up the development team to focus on delivering the end-to-end business value of the information supply chain.

## Table 5.19 Information Node Patterns Summary

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Icon] | INFORMATION NODE | What is the appropriate IT infrastructure to host information collections and information processes? | Related information processes and information collections should be hosted together in a server. |

## Information Node

### Context

You are designing an information supply chain and have a view on the information processes and information collections that are involved. The next question to consider is what type of IT infrastructure they should run on. This may be IT infrastructure that already exists or new.

This pattern language does not go into depth on how to design IT infrastructure for an information supply chain, but it does cover the basic notions of where information and the processes that operate on it are located because it affects the availability and efficiency of the information supply chains.

### Problem

What is the appropriate IT infrastructure to host information collections and information processes?

### Example

MCHS Trading is creating new customer care information processes that provide support for its customer-facing staff across all of the sales channels. Where should these new information processes run?

### Forces

- IT infrastructure takes resources—Needed resources include the power, space, and human effort to maintain the IT infrastructure.
- IT infrastructure is not always available—The IT infrastructure fails at inopportune moments and is also taken out of service from time-to-time for maintenance.
- Ownership of IT infrastructure is distributed—The IT infrastructure for an organization may be split up and managed by different groups, each providing different levels of service.
- IT infrastructure is specialized—The type of IT infrastructure required will depend on the type of workload the information processes are performing against the information collections.
- IT infrastructure needs specialists—Each type of IT infrastructure typically needs a specialist to maintain it.

### Solution

*Related information processes and information collections should be hosted together in a server.*

The server provides the execution environment for the information processes and collections. It also supports the INFORMATION NODE MANAGEMENT PROCESS to enable INFRASTRUCTURE OPERATORS to control the availability of the server (and, hence, the availability of the information processes and collections).

The server also provides the implementations of the INFORMATION SERVICE capabilities that enable an information process to access the information collections that are either in the local information node or remote from it.

Figure 5.35 is a schematic of a typical information node. A specialized type of information node may contain a subset of these components, or specialize on a particular type of process or information.
