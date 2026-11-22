+   • Support may be necessary to meet service agreements—Large, complex, and highly valuable information requires special support to ensure it can be accessed within agreed service levels.

+   • Majority of information is unstructured—Most electronic information today is unstructured data such as documents, images, and video.

+   • Different processes may use the same information instance—The same instance of a subject area may be used by information processes on different information nodes. This can result in it being stored multiple times and the values becoming out of synchronization.

# Solution

Organize the information collection so each instance is stored as a distinct entry that can be retrieved and maintained independently through the information collection’s information services.

There are a number of ways to structure an entry within an information collection. Some of them are covered by the STATIC STRUCTURE, DYNAMIC STRUCTURE, ENTRY-LEVEL STRUCTURE, and TAGGED MEDIA STRUCTURE patterns. Whatever the approach, the structure provides some constraints on what can be stored in the entry. These constraints can be quite strict, forcing an information process that is creating or updating the values to conform to predefined standards.

The information collection then supports LOCAL INFORMATION SERVICES that provide the operations that can be performed on the information entries. Operations would typically include the following:

+   • Retrieving a subset of information entries that match a certain criteria

+   • Retrieving, creating, updating, or deleting a specific information entry

+   • Iterating over the whole collection, or a subset, to perform an operation

When an information process is updating an information entry, it should lock it while the update is in progress. Approaches to locking an information entry are described by the LOCAL LOCKING, DISTRIBUTED LOCKING, and OPTIMISTIC LOCKING patterns.

In addition, the other information entry patterns define some more specialized operations. These patterns are LIFECYCLE STATES, UNIQUE ENTRIES, DEFERRED UPDATE, SOFT DELETE, PROXY, PROVENANCE, HISTORICAL VALUES, and RELATIONSHIPS.