+   • Where multiple names are found on the same record, such as spouses holding a joint Stores account, a SEPARATE ENTRIES pattern is used to create one record per individual.
+   • The dates and tax ID fields are transformed into the appropriate structure and format for the customer information collection through a RESTRUCTURE DATA pattern.
+   • The customer information has an ENRICH DATA pattern that adds information from a third-party source with demographic data, such as date of birth and gender, and with geospatial data from another third-party source.
+   • Customer information entries representing the same person are connected through a LINK ENTRIES pattern on common criteria of standardized name, address, tax ID, date of birth, and gender.
+   • Where multiple representations of the same person are identified, the customer information uses a MERGE ENTRIES pattern with a preference given to the most complete and most recent data.
+   • The consolidated customer information entries are then loaded into the Customer information collection in the target information node.

# Known Uses

Information reengineering is a primary activity in moving information from one information collection to another (extract, transform, load, or ETL, technologies being one example). Usage includes the following:

+   • Synchronizing multiple applications that host similar information collections
+   • Acquiring and merging (or consolidating) new information sources
+   • Populating and maintaining information collections stored in an INFORMATION WAREHOUSE, INFORMATION MART, INFORMATION ACTIVITY HUB, or INFORMATION ASSET HUB
+   • Transforming and receiving INFORMATION PAYLOADS from external systems

If no alteration of data is required, then INFORMATION REENGINEERING patterns are not required (as in Messaging technology).

# Related Patterns

The INFORMATION VALUES PROFILE describes the characteristics of the values within an information collection.
The SEMANTIC TAGGING and SEMANTIC MAPPING patterns can provide information on the relationship between source and destination information structures.