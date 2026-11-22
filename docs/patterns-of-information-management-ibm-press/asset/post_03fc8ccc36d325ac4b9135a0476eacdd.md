
## Information Ever-Greening Process

### Context

An organization wants to automate the quality management of its information.

### Problem

Information about the real world decays over time. The existing information processes are not able to guarantee that the contents of an information collection are up to date.

### Example

MCHS Trading wants to send promotional emails to its customers from time to time. When a new customer registers with E-Shop, he or she is asked to provide an email address, which will be used when sending the promotional material. In the United States, it is estimated that people change contact information, such as email addresses, on average about once every 3 months. This means that over time, the email addresses in the customer details in E-Shop are gradually becoming obsolete.

### Forces

- Unused information is out of date—It is typically the information that is not being accessed that is the most likely to be out of date.
- There is an increasing load on information nodes—Additional queries on an information collection will add load to its information node.
- Information is time sensitive—Time dependencies may require that incorrect or unlinked data be loaded into the target information node and linked and merged after that point.
- Many conditions cannot be automated—Issues from upstream in the information supply chain and some validation checks cannot be handled automatically and must be remediated through manual review.

### Solution

Set up a regular process that steps through the entries in the information collection and runs various validation checks against them, raising alerts where information values are found to be incorrect or stale.

An information ever-greening process provides continuous patching of the values within an information collection. It typically runs on the information node where the information collection is located, or in an INFORMATION BROKER that has access to the information collection.

### Consequences

#### Benefits:

- The ever-greening process detects and flags information that is potentially out of date.

#### Liabilities:

- There may be some latency introduced by the information ever-greening process to the information supply chain. It can result in additional processing load to the information node that hosts the information collections, affecting all information processes that use the information. The information ever-greening process should be throttled back to minimize the impact.

### Example Resolved

MCHS Trading has an integration job that systematically scans the customer details entries in the E-Shop application and flags those entries where the email address has not been verified for over 2 months. When a customer connects to the E-Shop, the flag is checked for his or her entry and if it is set, the customer is asked to verify that the email and phone number are correct.

### Known Uses

Ever-greening is typically supported by Master Data Management (MDM) products for detecting data decay and duplicate suspects. Ever-greening may trigger other automated processes such as requesting that customers provide updated address and phone information.

### Related Patterns

The information ever-greening process may detect errors that it cannot correct automatically. It will notify an INFORMATION REMEDIATION PROCESS to correct it. Similarly, the information ever-greening process may propose changes to make that must be submitted to a CLERICAL REVIEW PROCESS.

## Information Archiving Process

### Context

An organization wants to automate the quality management of its information.

### Problem

Eventually, entries in an information collection are no longer needed operationally, but must be retained for reference.

Once this happens, their presence in the information collection can start to impact the performance of the information processes using it.

### Example

The E-Shop application stores details of each customer’s orders. Three months after the order has been completed, this information is likely to be obsolete.

### Forces

- Increasing volume degrades query performance—Additional volume of data and queries on an information collection will degrade the performance of an information node.
- Regulations and policies set retention requirements—For some types of information, there are legal regulations that require an organization to retain information for many years. This retention period may be longer than the useful life of the originating application.

### Solution

Set up a regular archiving process to move the information that is no longer needed operationally to an archive store where it can be retrieved if necessary.

The information archiving process may run on the information node where the information collection is hosted, or on a remote information node (for example, where the information archive is located).

### Consequences

#### Benefits:

- The information collection that receives regular housekeeping, such as archiving of obsolete information, benefits from improved processing time and reduced online storage costs.

#### Liabilities:

- Information that has been archived needs to be associated with descriptive information that records where the information came from, how to read it, how long to keep it, and what level of security it should be given. If archived information must be kept for a long time, it must be read back and rearchived from time to time to refresh the media and ensure it is located on viable hardware for retrieval.

### Example Resolved

Due to tax reporting requirements, MCHS Trading cannot simply delete the details of each customer’s orders for several years. However, to save storage costs and reduce processing time, MCHS Trading implements an archiving process to move the order details to an offline archive store once it has been complete for 3 months.

### Known Uses

Information archiving is widely used by IT departments to remove older information to cheaper storage once the information processes running the business no longer need it. The archive repository provides a safeguard against an unusual circumstance where the old information is required.

### Related Patterns

A SCHEDULED INFORMATION TRIGGER will typically initiate an information archiving process.

## Provisioning Information Processes

The information processes shown in Table 7.6 support the implementation of INFORMATION PROVISIONING by providing different approaches to integrating and distributing information. They execute as information processes within an INFORMATION FLOW or within an INFORMATION NODE that is actively managing the receipt, distribution, and quality of the information in its node. The INFORMATION ASSET HUB is an example of this type of information node.

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | INFORMATION REPLICATION PROCESS | An exact copy of an information collection needs to be maintained. | Create an information process that is monitoring changes to the information collection and replicating them to the copy. |
| [Icon] | INFORMATION DEPLOYMENT PROCESS | Information must be proactively transformed and either (1) introduced into the information supply chain or (2) copied between two or more information collections within the information supply chain. | Create a process that is able to extract the required information, perform any necessary reengineering on it, and set it to the destination information collection(s). |
| [Icon] | INFORMATION RELOCATION PROCESS | Information must be moved from one location to another. | Create a recoverable process that is able to read and delete information from the source location and write it to the target system. |
| [Icon] | INFORMATION FEDERATION PROCESS | An information process needs up-to-date information that is stored in multiple information collections. | Create an information process that is able to retrieve and combine information from multiple information collections on demand. |
