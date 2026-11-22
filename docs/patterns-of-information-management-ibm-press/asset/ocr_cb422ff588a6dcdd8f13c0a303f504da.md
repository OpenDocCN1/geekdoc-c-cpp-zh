# Problem

An information process is not able to consume the information it needs, as it currently exists. This may be for structural or quality reasons.

# Example

MCHS Trading's Stores application maintains details of customers with a store card. These customer details must be synchronized with the Customer Hub. However, there are significant differences between the way customer details are stored in the Stores and Customer Hub information collections. For example,

+   - The Stores application stores date fields in a character string format, whereas the Customer Hub uses a standard database date format.
+   - Similarly, the tax identifier is stored in a format with hyphens in the Stores application, but the Customer Hub uses only numeric data.
+   - The Stores application stores the customer name and address in single free-form fields, which are difficult to use to link customer records unlike the Customer Hub where the data is stored in parsed and well-defined fields.

# Forces

+   - Implementations differ—The information structures used with each information node cannot be changed (this is particularly true when the information originates from or is flowing to third parties, such as government agencies or existing or packaged applications).
+   - Information validation is sporadic—Not all information processes validate new information entered via its user interfaces or imported from external sources.

# Solution

Insert capability to transform the information so it is consumable by the information process.

This capability is called an information reengineering step. It executes as a step in an information process. This step may be in the original information process that needs the information, or in another information process that is preparing information in advance. See Figure 8.2.