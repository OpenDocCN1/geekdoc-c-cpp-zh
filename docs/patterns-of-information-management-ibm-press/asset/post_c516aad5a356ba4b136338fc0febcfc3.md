
## Problem

An information node is merging and restructuring information entries while remote information nodes are retrieving specific information entries.

What information key should a remote information process use to retrieve information after the information entry has been merged with another?

## Example

MCHS Trading wants to have a single information entry in its Customer Hub for each individual customer. The customer information is supplied from E-Shop, Mail-Shop (in new orders), and Stores. Details about an individual customer may come in independently from each of these three applications and be stored in separate information entries. Subsequent processing in the Customer Hub may detect these duplicate entries and merge them together. What is the customer’s identifier (CID) before and after the merge?

## Forces

- Multiple ways to identify a particular piece of information often exist in the real world—These are often not completely unique. For example, there are many people who have the same name—particularly those in the same family, possibly at the same address.

- Many information collections use their own scheme for identifying their information entries—This is provably true of information collections implemented in applications where LOCAL PROVISIONING is assumed.

- Incomplete or incorrect data may result in incorrect identification and labeling of information entries.

- Many applications are designed with only local scope in mind—This can cause issues in ensuring unique identifiers when information is distributed beyond its original scope.

## Solution

Ensure an information entry that has been formed from the merging of two other entries is still returned with either one of the keys from the merged records.

The consolidation (or subsequent splitting) of multiple information entries requires consistent access to any of the individual entries over time, as seen in Figure 5.33.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_347_0.png)

Figure 5.33 Stable Key solution.

## Consequences

### Benefits:

- Stable keys enable an information node that is accessing the information collection through its information services to save the key in another collection as a method of linking together related information entries in different information collections.

### Liabilities:

- Because stable keys must be maintained over time in a consistent fashion, it can be expensive to change or introduce stable keys. Where stable keys cannot be introduced, other keys must be translated, mapped, and linked to simulate stable key support, usually in cross-reference files. Maintenance of such cross-references can be time consuming and prone to error.

## Example Resolved

When information entries in the Customer Hub are consolidated, the consolidated information entry is given a new unique information key and the keys from the original information entries are associated with the new information entry as stable keys. An information process can retrieve the new information entry using either the new key or the stable keys.

Figure 5.34 shows the merging of two customer records: 57293200 and 25802823. A new information entry called 75828499 is created, which can be accessed using any of these keys: 57293200, 25802823, or 75828499. Because the Customer Hub supports caller's key, it can also be accessed using the account identifiers as long as the account type is also supplied.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_348_0.png)

Figure 5.34 Merging information entries in Customer Hub.

## Known Uses

Stable keys are typically stored in Master Data Management (MDM) hubs that are merging and splitting information entries.

## Related Patterns

The MERGE ENTRIES and SEPARATE ENTRIES patterns in the information reengineering steps pattern group describes how information entries are merged together and split apart.

An INFORMATION ASSET HUB supports stable keys to reduce the impact on other information nodes when it merges or splits an information entry.

## Structures for an Information Entry

When we talk about the different types of information and unstructured data. These classifications are a little misleading because most, if not all, digital data has some structure to it (even if it is merely binary); otherwise, it would not be possible for it to be read and processed. However, there is a difference in how fine-grained the structuring is and how rigorously the structure is enforced.

The patterns summarized in Table 5.16 illustrate some of the approaches to structuring information within an information entry. The choice of approach is dependent on how consistent the attributes are between each information entry and how frequently the number and types of attributes change.

The structure of an information entry is typically called an INFORMATION SCHEMA. It is often derived either from an INFORMATION MODEL or through configuration administered by the hosting INFORMATION NODE.

Table 5.16 Information Entry Patterns—Structure

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | STATIC STRUCTURE | The values stored in an information entry need to be accessed with minimum processing. | Use a predefined static data schema that governs how the values in an information entry are formatted. Use the schema consistently for all entries. Embed the data schema in the information store and use it for all access to the information collection. |
| [Icon] | DYNAMIC STRUCTURE | The structure of the information entries in an information collection must expand over time without requiring development effort. | Provide an interface on the information node to add new optional attributes to an information collection’s data schema. Use self-describing data structures on external interfaces with the ability to query the schema. |
| [Icon] | ENTRY-LEVEL STRUCTURE | Each entry in an information collection must be structured differently. | Enable an INFORMATION SCHEMA to be associated with one or a group of information entries within an information collection. |
| [Icon] | TAGGED MEDIA STRUCTURE | Each entry in an information collection contains what is called unstructured data, for example, text, documents, audio, or video. We call this information unstructured, but it does have some structure to it. | Create a set of structured “tags” that describe the characteristics of the unstructured data. |

## Locking for an Information Entry

Often an information process needs to make multiple calls to an information entry when it is updating it. An information node can provide locking services to enable an information process to ensure that the values don't change while it is working with it. There are different approaches to locking that are well understood. Table 5.17 summarizes some of the more popular ones in use.

Table 5.17 Information Entry Patterns—Locking

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Icon: Two padlocks] | LOCAL LOCKING | An information node needs to ensure each process it is performing in parallel works with consistent information during its lifetime. | Provide the ability for an information process to lock information entries locally within the information collection. |
| [Icon: Distributed locks] | DISTRIBUTED LOCKING | An information node needs to coordinate changes to information in multiple information nodes. | Provide a pessimistic locking scheme in each of the called information nodes that can be controlled by the calling information node. |
| [Icon: Pencil with check] | OPTIMISTIC LOCKING | When an occasional change is made to an information entry, it should have minimal performance impact on the frequently occurring read operations. | Use an optimistic locking scheme where the update() operation passes in the time stamp of the information entry when it retrieved it. If no changes have been made since then, the update() succeeds. Otherwise, it is rejected. |

## Specialized Operations for an Information Entry

The patterns in Table 5.18 describe specialized capabilities that an information node can support to manage the quality of information entries within its locally hosted information collections. These capabilities are typically available in an INFORMATION ASSET HUB.

Table 5.18 Information Entry Patterns—Specialized Operations

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Icon: Connected nodes] | LIFECYCLE STATES | Not all operations on an information entry are valid all of the time. | Use a state machine to model the life cycle of an archetypal information entry in the information collection. For each entry, record its current state. When an operation is issued against an entry, its state is checked to ensure the operation is allowed at this time. |
