
## Example Resolved

MCHS Trading creates two information mining stores for the analysis of its customer, order, and product information as seen in Figure 5.64.

For the next best action solution, MCHS Trading creates an information mining store called Next Best Action Analysis Store. It is refreshed regularly from the Reporting Hub using MIRRORING PROVISIONING to ensure the analysis continues to use the latest information.

From time to time, MCHS Trading also has an information mining store called Marketing Analysis Store that is used for ad hoc analysis of product sales to plan marketing campaigns. This node is provisioned from the Reporting Hub using SNAPSHOT PROVISIONING whenever it is needed.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_425_0.png)

Figure 5.64 Information mining stores in MCHS Trading.

## Known Uses

Using an information mining store to work on a local copy of an organization’s information is a common approach for analysis. Often, it is implemented as a directory of files, or a database or data mart. This is also known as a type 4 operational data store (ODS) that is supporting data mining or related processes.

## Related Patterns

The INFORMATION ANALYSIS NODE runs the information processes that will analyze the information hosted by the information mining store.

## Summary of Information Nodes

The information node pattern group provides some insight into the wide variety of systems that an organization may deploy. Some applications, directly supporting the business. These systems are the source of new information for most information supply chains. They may also be the destination—particularly as more operations become real time. In between them, there are the provisioning, consolidating, and managing information nodes that connect, transform, consolidate, and redistribute information between the applications. Many of these nodes are supported by basic middleware software, such as databases and application servers. What we have tried to capture in these patterns are the roles these information nodes play in the end-to-end management of an organization's information.

The sophistication of the nodes that link the applications has grown steadily over time. The integration and consistency of an organization's operation is necessary for financial, regulatory, and market reasons. Customers expect to be treated as individuals and, at the same time, expect an organization to act as a single coherent unit toward them. As a result, these nodes have become business critical to the organization.

Information nodes such as the OPERATIONAL STATUS STORE, INFORMATION WAREHOUSE, and INFORMATION ASSET HUB are well established in many organizations today. We also included some newer kinds of information nodes, though their roles are still evolving. These are the MAP-REDUCE NODE and STREAMING ANALYTICS NODE. They are designed to handle new sources of information, such as high-velocity external sensor/device readings and huge volumes of textual and other types of media information. This information is available to the organization from external sources. It seems relevant, but needs a different approach to process it. Existing enterprise information is purposefully collected and reflects activity within the organization. The efforts are around collecting it, maintaining it, and getting value from all of it. These new sources of information reflect a wide variety of activity, and contain values that are largely irrelevant, or of dubious quality. However, hidden within them are nuggets of very valuable information. Finding these nuggets requires more of an opportunistic, prospecting approach to be continuously applied and, when they are found, to act on them immediately, typically by feeding them into the information supply chains of the existing systems.

The next few years are going to be very exciting as we learn how best to handle this enormous influx of data. No doubt new information node patterns will emerge as our understanding and experience evolves.

## Summary

This chapter focused on what is called *information at rest*. It covered:

- The INFORMATION SERVICE pattern group—The interfaces to information.
- The INFORMATION COLLECTION pattern group—The stores of information.
- The INFORMATION ENTRY pattern group—The organization of information within the information collections, including how information is identified (the INFORMATION KEY pattern group).
- The INFORMATION NODE pattern group—The servers that host all these capabilities along with the INFORMATION PROCESS pattern group (Chapter 7, “Information Processing”) that manipulates the information.

The next chapter, Chapter 6, “Information in Motion,” is about *information in motion*. This describes the mechanisms for moving information between the information collections in different information nodes.

## Information in Motion

This chapter discusses the patterns that cover how information is shared between the organization's information nodes. There are two pattern groups:

- The information requests patterns cover how information is accessed directly from a remote information node.
- The information flow patterns cover how information is copied between information nodes.

Figure 6.1 shows where these pattern groups fit in the pattern language.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_428_0.png)

Figure 6.1 The information in motion pattern groups within the context of the pattern language.

## Information Request Patterns

Information processes need to access stored information while they are running. This needs to be retrieved synchronously as part of the information process’s logic. The information it needs may be in an information collection that is local (that is, running in the same information node as the information process) or remote (residing in a different information node).

The information request pattern group covers the basic mechanism for requesting information from a remote information collection. Information requests are the underpinning of the REMOTE INFORMATION SERVICE because they enable an information process to interact with an information collection on a remote information node as if it were local.

The lead information request pattern is shown in Table 6.1 and covers the basic mechanism of an information request. This is followed by summaries of more specialized interactions that cover different operations, such as create, update, and delete.

## Table 6.1 Information Request Pattern Summary

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Image] | INFORMATION REQUEST | An information process needs to work with information located on a remote information node. | Open a communication link with the remote information node and exchange the information and associated commands using an agreed-upon protocol. |

## Information Request

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_429_0.png)

### Context

An organization’s information is distributed among its INFORMATION NODES.

### Problem

An information process needs to work with information located on a remote information node.

The information process will call a REMOTE INFORMATION SERVICE to access the information collection. How is the remote information service implemented?

### Example

MCHS Trading’s Customer-Care application needs to work with customer details that are stored in the Customer Hub application.

### Forces

- Multiple information processes often work with the same stored information. This information may be located on a different information node.
- An information node is not always running.
- The structure in which information is stored is not always the most convenient structure for a consuming information process.
- If the structure of an information collection is changed, it may affect all information processes that use it.

### Solution

Open a communication link with the remote information node and exchange the information and associated commands using an agreed-upon protocol.

The full exchange is described below and it is illustrated in Figure 6.2 that follows:

- The information process makes a request to the remote information service, passing parameters that described the request.
- The remote information service formats the request and its parameters into an INFORMATION PAYLOAD and sends it to the information node where the information collection resides.
- The information payload is received, unpacked, and the parameters are used to invoke a local information service.
- The results of the local information service are formatted into another information payload and sent back to the originator to be returned to the information process.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_430_0.png)

Figure 6.2 Information Request solution.
