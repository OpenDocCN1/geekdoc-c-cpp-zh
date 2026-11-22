
## Solution

Group together related information attributes that follow the same life cycle and manage them appropriately.

In information management, we think about the organization's information as a set of linked information elements. An information element is a collection of attributes that relates to a specific object, person, organization, activity, event, result, or concept.

An information element can be any size—from a few bytes representing a reading from a sensor, to details about a person, to a document describing how to fix an engine, to a multigigabyte result of a scientific simulation.

No matter what the size of an information element, its important characteristic is that the information within it follows the same life cycle—so we can manage the content of an information element in a consistent way.

The specifics of an information element's life cycle will depend on the INFORMATION PROCESSES that are manipulating it, but, in general, the information element will follow one of the following patterns:

- **INFORMATION ASSET**—The record of a core component or asset of the business, such as an organization, person, real-world concept, object, product, or physical assets. The lifetime of an information asset is typically of long duration and its values change slowly. Many information processes throughout the organization use this information so there are many copies that need to be synchronized.

- **INFORMATION ACTIVITY**—The record of an activity that the organization is performing or monitoring. The information activity element is created when the activity starts. As the activity progresses, more information is added to it to reflect the current state of the work. When the activity completes, the information activity element is no longer updated, but can be kept for reference. Eventually, it is deleted. Key attributes within an information activity may be INFORMATION LINKS to information assets and information events.

- **INFORMATION EVENT**—The record of an event that has occurred. This would include when, where, and in what context the event occurs. Information event elements typically do not change in their core values once they are created, although other information elements may be linked to it to describe the context in which the event occurred and any action taken as a result.

- **INFORMATION PROCESSING VARIABLES**—Private information values used by an information process as it executes. These values describe the context in which the process was started and in which information is being gathered from the information users of the information process. Some values are implicit in the code that drives the information process. Often the initial values of these information processing variables come from an information event that triggered the process to start. It is augmented with information from the information users and it, in turn, populates an information activity, which is the persisted information about the work that the information process is supporting.

- **INFORMATION PAYLOAD**—Information values packaged up for sending over the network. Information payloads have a short lifetime. At the start, they reflect the originator’s view of the information. As it flows through the network, it may be transformed and enriched to match the needs of the destination(s).

- **INFORMATION LINK**—Attributes that provide the information necessary to identify and retrieve values from a specific information entry stored in a different information collection. The information link is typically stored as an attribute in another information element and the information processes managing the hosting information element control its lifetime. So the life cycle of an information link is different from the information entry it represents—creating some interesting challenges.

- **INFORMATION METRIC**—Information values that have been derived from other values to illustrate how well the organization is performing in a particular aspect of its operation. Information metrics are constantly refreshed, but maintain a historical record of their values to allow point-in-time queries.

- **INFORMATION CODE**—A representation of an information value. Sets of related information codes are grouped together into code tables and are used to govern the values used in an information attribute.

- **INFORMATION SUMMARY**—Summarized information kept for historical analysis. It is updated periodically as time passes because more values become available for summarization.

Information about a subject area (topic) is not restricted to a single kind of information element. For example, consider the customer details subject area. When information is being collected to register a new customer, customer details are collected in information process variables and then possibly stored in an information activity if this is an auditable process. When the customer is established, his or her details will be managed as an information asset. When information about a customer is sent between information nodes, it is stored in an information payload. An order may link to customer details using an information link and, finally, customer details may appear in information summaries and information metrics for reporting purposes.

This example illustrates the importance of identifying and classifying the information elements because these are the strongest indicators of how each piece of information should be managed.

Also notice that information elements reference one another and some elements are created from others. As a result, errors should be removed from information as early as possible because they can rapidly become proliferated to multiple information collections, which in turn impacts multiple information processes. In addition, we must consider the following:

- How we manage different information elements that may nominally carry the same information but are located in different places and hosted by different technology

- How we maintain relationships between different kinds of information elements when each has its own independent life cycle

Some answers to these questions can be found in the pattern descriptions for the specialized information elements and their related patterns.

## Consequences

### Benefits:

- Understanding the information elements associated with the information processes of an organization helps to ensure the information is properly managed throughout its life cycle.

### Liabilities:

- Organizations typically have limited budgets for information management. The temptation is to categorize all of the information it manages—taking time and resources and yielding limited value. It is important to focus on the information that supports the most critical information processes for the organization. Once this is properly categorized and managed, the next focus should be on removing the information that either has no value, or represents a liability because it is inaccurate or obsolete.

## Example Resolved

In order to sell goods to its customers, MCHS Trading manages information elements relating to its customers, the products it sells, and the orders that have been placed. MCHS Trading also needs to create invoices, packing lists, and process payments.

Figure 4.2 shows where this information is located and the type of life cycle it belongs to. Notice that even for this fairly simple use case, there is a lot of information required and it is duplicated across many of the INFORMATION NODES (systems). Each copy is likely to be structured differently.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_138_0.png)

Figure 4.2 Examples of information elements in MCHS Trading's information nodes.

## Known Uses

The generic concept of an information element is defined during the logical modeling of information structures. Groups of related attributes—for an object, for example, or an entity or a table—are referred to as model elements.

Aspects of an organization's information are classified into different kinds of information elements whenever an investment is being considered. This could be during the formation of the INFORMATION STRATEGY, when an INFORMATION GOVERNANCE PROGRAM is being set up or extended, or at the start of an INFORMATION SOLUTION. Further information elements are identified as these projects progress.

Practitioners recognize the different kinds of information elements, identifying and cataloging their occurrences whenever they are found, and using specialized technology to manage them. Associated practices on how to manage each kind of information element have also been developed. These are documented in the pattern descriptions for each kind of information element. However, to illustrate the point here, consider the INFORMATION ASSET pattern. This type of information element is often referred to as master data. Master data is managed using the Master Data Management (MDM) practices and there are specialized MDM technologies to manage this information. Now consider the INFORMATION LINK pattern. There are standards developed around this type of data such as the World Wide Web Consortium (W3C)'s
