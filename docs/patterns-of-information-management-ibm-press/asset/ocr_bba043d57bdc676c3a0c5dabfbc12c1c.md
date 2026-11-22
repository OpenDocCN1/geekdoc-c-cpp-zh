# Table 5.7 Complete Coverage Pattern

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Icon] | COMPLETE COVERAGE | An organization needs an information collection that can store all attributes that are known about a subject area. | Create an information collection that supports all of the attributes for the subject area. |

# Core Coverage

Core coverage contains just enough information to identify the instance. It is typically used to correlate information entries from different information collections together and so will contain all of the known information keys for the instance. For example, in order to consolidate customer information from the E-Shop and Stores applications, there is a minimal set of attributes required by the consolidation process, including the customer’s name and address, phone, and possibly email and date of birth.

# Table 5.8 Core Coverage Pattern

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Icon] | CORE COVERAGE | An organization needs an index of the instances of a particular subject area. | Create an information collection that supports the minimal set of attributes necessary to understand the critical values that identify each unique instance within the subject area. |

# Extended Coverage

Extended coverage provides the key attributes for a subject area that are most widely used in the organization as well as the additional attributes needed by those information processes that use the information (these attributes often include: processing dates, status flags, relevant code values, and similar information elements).