# Table 5.14 The Mirror Key Pattern for Copies of Information Collections

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | MIRROR KEY | What is the appropriate scheme for identifying the information entries in a new information collection that is provisioned from an existing information collection? | Use the same keys as the source. |

The remaining key patterns shown in Table 5.15 are for hubs such as the INFORMATION ASSET HUB. The aggregate key is used for their internal identifier. The caller's key is used for matching entries from source systems and simplifying the use of the information services. The stable key enables other information collections to store it as a reliable link to the information entries even when the hub is merging duplicate instances.

# Table 5.15 Information Key Patterns for Information Hubs

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | AGGREGATE KEY | What should be the identity of an information entry that is derived by dynamically combining information values from multiple sources, all of which use different key values? | Assign a new unique key value to the aggregated record. |
| [Icon] | CALLER'S KEY | When the unique identifiers for a collection of information entries change because they are moved to a new information collection, how are the references to them, which use the original unique identifiers and are stored in related information collections) reconciled with the unique identifiers in the new source of information? | For each entry, store the appropriate key from the remote information collection along with the identifier of the remote information collection. |
| [Icon] | STABLE KEY | What should be the identity of information entries that are being merged and restructured on an ongoing basis? | Ensure an information entry that has been formed from the merging of two other entries is still returned with either one of the keys from the merged records. |