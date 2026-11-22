# Example

The E-Shop application stores details of each customer’s orders. Three months after the order has been completed, this information is likely to be obsolete.

# Forces

+   • Increasing volume degrades query performance—Additional volume of data and queries on an information collection will degrade the performance of an information node.

+   • Regulations and policies set retention requirements—For some types of information, there are legal regulations that require an organization to retain information for many years. This retention period may be longer than the useful life of the originating application.

# Solution

Set up a regular archiving process to move the information that is no longer needed operationally to an archive store where it can be retrieved if necessary.

The information archiving process may run on the information node where the information collection is hosted, or on a remote information node (for example, where the information archive is located).

# Consequences

# Benefits:

+   • The information collection that receives regular housekeeping, such as archiving of obsolete information, benefits from improved processing time and reduced online storage costs.

# Liabilities:

+   • Information that has been archived needs to be associated with descriptive information that records where the information came from, how to read it, how long to keep it, and what level of security it should be given. If archived information must be kept for a long time, it must be read back and rearchived from time to time to refresh the media and ensure it is located on viable hardware for retrieval.

# Example Resolved

Due to tax reporting requirements, MCHS Trading cannot simply delete the details of each customer’s orders for several years. However, to save storage costs and reduce processing time, MCHS Trading implements an archiving process to move the order details to an offline archive store once it has been complete for 3 months.