# Known Uses

Unique identifiers are typically termed keys, which is where the name of this pattern comes from. For example, database systems use a particular nomenclature of primary, foreign, and natural keys. These terms refer to the style of key in use in an information entry:

+   * Primary key is the unique key that identifies an information entry.
+   * Foreign key is the unique identifier of another information entry that this information entry is linked to.
+   * Natural key refers to the use of existing attributes as the information key. This is described in the NATURAL KEY pattern.

# Related Patterns

The INFORMATION VALUES PROFILE pattern can provide information on the information key(s) in each information collection.

Linking information entries is covered in more detail in the INFORMATION LINK pattern from the information elements pattern group.

Where information collections contain the same or similar information but do not have common INFORMATION KEYS, an INFORMATION REENGINEERING PROCESS including a LINK ENTRIES step may be needed to connect the information together.

# Local Key

![](bbox=[0.21, 0.57, 0.32, 0.61])

# Context

An INFORMATION ENTRY typically represents something discrete—for example, a concept, person, thing, event, or activity—that is also documented in other information collections owned by the organization. Customers, suppliers, external publications, and other sources often refer to it outside of the organization, too. Having a unique identifier for each information entry is useful to be sure that people and systems are referring to the same instance, both for retrieving the right stored information or linking between information entries.

# Problem

An information node needs to uniquely identify each entry in an information collection for its own internal use.

# Example

The E-Shop application needs to assign a unique identifier to an order when the order is created.