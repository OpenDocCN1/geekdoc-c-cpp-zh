
Table 5.9 Extended Coverage Pattern

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| | EXTENDED COVERAGE | An organization needs an information collection that can store all of the attributes required by a diverse range of information processes. | Create an information collection that supports the minimal set of attributes necessary to understand the essence of each instance within the subject area plus any additional attributes needed by the consuming information processes. |

## Local Coverage

Local coverage describes an information collection that is needed by the local information processes. For example, the E-Shop only requires some basic information regarding the customer: name, address, phone, email, and credit card information for the order.

Table 5.10 Local Coverage Pattern

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| | LOCAL COVERAGE | An information node needs to store the attributes used by its locally hosted information processes. | Create an information collection that just has the attributes to support the consuming information processes. |

It should be noted that a given information collection's coverage may change over time based on new requirements and the evolution of the information supply chain, the business and information strategies, and the IT landscape.

## Summary of Information Collections

The information collection pattern group describes how to classify and characterize stored information from the point of view of where it is located, how it is used, and what it contains. These classifications help you make design choices for how information should flow between the information nodes owned by the organization. The classifications offered by each of the pattern groups are complementary and can be combined to build up a picture of the role of an information collection in an information supply chain. The icons for these patterns can also be combined to show how an information collection has been categorized. Figure 5.24 illustrates combination icons for usage, scope, and coverage.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_321_0.png)

Figure 5.24 Icon combinations for an information collection.

## Information Entry Patterns

The INFORMATION COLLECTION pattern group introduced the notion that an organization’s information should be divided into logical groups, or collections. This section focuses on information collections that contain structured information. This means that the information within the collection is organized according to a well-known structure.

These structured information collections typically hold information from a single subject area. Customer details are an example of a subject area.

Within a subject area, there are distinct instances that must be recorded. For example, MCHS Trading has a customer called Alistair Steiff and another customer called Daisy Steiff. The information about Alistair represents one instance of the customer details and the information about Daisy represents another instance of customer details.

The information entry patterns consider different design choices for how distinct instances are structured within an information collection. There are many choices and so this pattern group is further subdivided in nested pattern groups covering identity, structure, locking, and behavior.

The lead pattern of the entire group is shown in Table 5.11. This is followed by summaries of some variations on this pattern.

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | INFORMATION ENTRY | Distinct instances of a subject area need to be stored in an information collection. | Organize the information collection so each instance is stored as a distinct entry that can be retrieved and maintained independently through the information collection's information services. |

## Information Entry

### Context

An information collection is a logical grouping of related information.

### Problem

Distinct instances of a subject area need to be stored in an information collection.

Each instance of a subject area will have multiple information values associated with them. These values are characterized by attributes. The attributes define the types of the information values that are to be stored.

### Example

The MCHS Trading E-Shop application stores information about its customers in its customer details information collection. How is information about each individual customer organized to ensure information about different people is not mixed together?

### Forces

- Unique instances of information must be distinct—Information about each individual instance of a subject area needs to be kept distinct while managed in a consistent manner with the other instances.
- Instances must be identifiable—An individual instance needs to be identifiable from other instances.
- Instances must have correct values—An individual instance needs to contain valid values.
- Same change may require propagation to all instances—Sometimes the same change needs to be made to all instances within a subject area.
- Distinct instances may need to be grouped or summed—Sometimes it is important to know how many distinct instances are known about so they may be either counted or categorized.
- Support may be necessary to meet service agreements—Large, complex, and highly valuable information requires special support to ensure it can be accessed within agreed service levels.
- Majority of information is unstructured—Most electronic information today is unstructured data such as documents, images, and video.
- Different processes may use the same information instance—The same instance of a subject area may be used by information processes on different information nodes. This can result in it being stored multiple times and the values becoming out of synchronization.

### Solution

Organize the information collection so each instance is stored as a distinct entry that can be retrieved and maintained independently through the information collection’s information services.

There are a number of ways to structure an entry within an information collection. Some of them are covered by the STATIC STRUCTURE, DYNAMIC STRUCTURE, ENTRY-LEVEL STRUCTURE, and TAGGED MEDIA STRUCTURE patterns. Whatever the approach, the structure provides some constraints on what can be stored in the entry. These constraints can be quite strict, forcing an information process that is creating or updating the values to conform to predefined standards.

The information collection then supports LOCAL INFORMATION SERVICES that provide the operations that can be performed on the information entries. Operations would typically include the following:

- Retrieving a subset of information entries that match a certain criteria
- Retrieving, creating, updating, or deleting a specific information entry
- Iterating over the whole collection, or a subset, to perform an operation

When an information process is updating an information entry, it should lock it while the update is in progress. Approaches to locking an information entry are described by the LOCAL LOCKING, DISTRIBUTED LOCKING, and OPTIMISTIC LOCKING patterns.

In addition, the other information entry patterns define some more specialized operations. These patterns are LIFECYCLE STATES, UNIQUE ENTRIES, DEFERRED UPDATE, SOFT DELETE, PROXY, PROVENANCE, HISTORICAL VALUES, and RELATIONSHIPS.

### Consequences

### **Benefits:**

- Well-defined structured information entries with strong enforcement of valid values within them simplify the work of an information process that is consuming the information because they can make assumptions about the meaning and quality of the information.

### **Liabilities:**

- Over time, the requirements covering the types of information that should be stored will change, and as a result, the implementation of the information collection will have to be updated and the existing information migrated to the new structure.

### Example Resolved

The MCHS Trading E-Shop application requires that a given customer create an account name and password when ordering as well as a shipping address, phone number, email address, and credit card information. Each customer account name serves as a unique INFORMATION KEY, and a given customer account can only occur once—other customers attempting to create an account with the same account name are informed that they must create a different account name.

MCHS Trading realizes that a given customer may, in fact, use another family member’s account name or create multiple account names (often because they forgot they already created one). They do not attempt to resolve this in the E-Shop application, but deliver all customer account names and information to the Customer Hub for resolution and consolidation, if appropriate.

### Known Uses

The information entry pattern describes how structured information stores are organized. For example,

- When a database table is being used to store an information collection, an entry is stored in a row in that table.
- When a file is used to store an information collection, a record (or row) is often used to represent an information entry.

### Related Patterns

The information entry is located in an INFORMATION COLLECTION.

An INFORMATION KEY is an attribute in an information entry that is its unique identifier within the information collection.
