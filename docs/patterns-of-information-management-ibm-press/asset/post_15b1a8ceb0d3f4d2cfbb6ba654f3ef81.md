
## Example Resolved

Shipping uses the key value located in the “order-id” attribute of the order INFORMATION PAYLOAD it receives from the order-taking applications. This is based on the key value used when the order was created in the originating application. The initial key value is augmented in the INFORMATION FLOW with a code value that indicated which order-taking application created the order. In addition, the Mail Shop’s key value is also augmented with a time stamp because Mail-Shop uses a RECYCLED KEY.

## Known Uses

Mirror key is a common pattern used when information is being distributed.

## Related Patterns

Mirror keys are useful when a copy of an information collection is being synchronized using MIRRORING PROVISIONING.

## Aggregate Key

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_340_0.png)

### Context

An INFORMATION ENTRY typically represents something discrete—for example, a concept, person, thing, event, or activity—that is also documented in other information collections owned by the organization. Customers, suppliers, external publications, and other sources often refer to it outside of the organization, too. Having a unique identifier for each information entry is useful to be sure that people and systems are referring to the same instance, both for retrieving the right stored information or linking between information entries.

### Problem

What should be the identity of an information entry that is derived by dynamically combining information values from multiple sources, all of which use different key values?

### Example

MCHS Trading’s Customer Hub is receiving customer details from a variety of systems. What should it use as an information key for the customer details information entries it stores?

### Forces

- Multiple ways to identify a particular piece of information often exist in the real world—These are often not completely unique. For example, there are many people who have the same name—particularly those in the same family, possibly at the same address.
- Many information collections use their own scheme for identifying their information entries—This is particularly true of information collections implemented in applications where LOCAL PROVISIONING is assumed.
- Incomplete or incorrect data may result in incorrect identification and labeling of information entries.
- Many applications are designed with only local scope in mind—This can cause issues in ensuring unique identifiers when information is distributed beyond its original scope.

### Solution

Assign a new unique key value to the aggregated record.

This unique key has no relationship to the information keys used in the source information nodes. This is because the information keys from the sources are likely to be LOCAL KEYS and not unique beyond the scope of their information collection. See Figure 5.29.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_341_0.png)

Figure 5.29 Aggregate Key solution.

### Consequences

### Benefits:

- All of the information entries in the destination information collection have consistent unique identifiers.

### Liabilities:

- If the original source information nodes send updates, the hub needs to be able to map the information to their local version of the information entry because the key value will be different. Supporting CALLER'S KEY as well as aggregate key provides the mapping from the aggregate key to the incoming key.

### Example Resolved

Customer Hub assigns its own unique identifier to each of its customer details information entries. This key is private to its internal operation. Information processes in other information nodes reference these information entries through the CALLER'S KEY or the STABLE KEY because neither of these keys is affected by the merges and splits of the information entries.

Figure 5.30 shows customer information from E-Shop (top left) and Stores (top right) being consolidated into a single information entry in Customer Hub (bottom middle) with a new unique identifier (called Customer Id or CID) of 25802823.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_342_0.png)

Figure 5.30 Consolidating customer information from E-Shop and Stores.

### Known Uses

Aggregate keys are used in a hub where information is being consolidated from multiple sources. They are sometimes known as surrogate keys if they are never exposed outside of the information collection and caller's key and/or stable keys are being used to provide externally accessible information keys. Aggregate keys are commonly used in Electronic Data Interchange (EDI) where each involved party needs appropriate links to its local information collections as well as keys that identify the other party.

### Related Patterns

The aggregate key is built using a LOCAL KEY. We call it out as a separate pattern because the problem is different.

The keys from the other sources may be stored as additional attributes in the information entry. This enables them to be used in searches. This is an example of the CALLER'S KEY pattern.

## Caller's Key

### Context

An INFORMATION ENTRY typically represents something discrete—for example, a concept, person, thing, event, or activity—that is also documented in other information collections owned by the organization. Customers, suppliers, external publications, and other sources often refer to it outside of that organization, too. Having a unique identifier for each information entry is useful to be sure that people and systems are referring to the same instance, both for retrieving the right stored information or linking between information entries.

### Problem

*A remote information node needs to retrieve an information entry using its own local key.*

### Example

MCHS Trading’s Customer Hub is receiving customer details from a variety of systems. What should it use as an information key for the customer details information entries it stores?

### Forces

- Multiple ways to identify a particular piece of information often exist in the real world—These are often not completely unique. For example, there are many people who have the same name—particularly those in the same family, possibly at the same address.
- Many information collections use their own scheme for identifying their information entries—This is particularly true of information collections implemented in applications where LOCAL PROVISIONING is assumed.
- Incomplete or incorrect data may result in incorrect identification and labeling of information entries.
- Many applications are designed with only local scope in mind—This can cause issues in ensuring unique identifiers when information is distributed beyond its original scope.

### Solution

For each entry, store the appropriate key from the remote information collection along with the identifier of the remote information collection.

This key then acts as an alternative unique identifier for the entry. See Figure 5.31.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_344_0.png)

Figure 5.31 Caller's Key solution.

### Consequences

### Benefits:

- Caller's keys allow a remote information node to use its own unique key to access equivalent information in the local information collection.

### Liabilities:

- Caller's keys require a mechanism to associate the keys from the calling systems with the keys from the local system. This should be done dynamically when each remote information node shares information.

### Example Resolved

In addition to its locally assigned customer ID, the Customer Hub also stores the information keys from the E-Shop and Stores applications when it receives information about a customer from them. Figure 5.32 shows the consolidated information in information entry 25802823. This information entry can be accessed either using 25802823 or using either of the account numbers as long as the account type is also supplied.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_345_0.png)

Figure 5.32 Retaining the E-Shop and Stores keys in a customer record.

### Known Uses

Master Data Management (MDM) hubs should support caller's keys to simplify the retrieval of the information it manages from remote information nodes. Information exchanges with external third parties typically need caller's keys.

### Related Patterns

INFORMATION ASSET HUBS using caller's key typically have an AGGREGATE KEY for their own internal use. This provides faster access to the information because it is possible to implement the aggregate key with the database primary key support.

## Stable Key

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_345_1.png)

### Context

An INFORMATION ENTRY typically represents something discrete—for example, a concept, person, thing, event, or activity—that is also documented in other information collections owned by the organization. Customers, suppliers, external publications, and other sources often refer to it outside of the organization, too. Having a unique identifier for each information entry is useful to be sure that people and systems are referring to the same instance, both for retrieving the right stored information or linking between information entries
