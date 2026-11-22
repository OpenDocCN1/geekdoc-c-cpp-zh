# Problem

An information process is not able to consume information that is structured differently from the intended information collection.

Although two information nodes contain information collections for the same information subject area, there is no guarantee that the information nodes will store the information collections in the same format as each other. When information flows between the information nodes, this difference must be reconciled.

# Example

MCHS Trading must move customer data from a Sales Account information collection to a Customer information collection and needs to restructure the data format:

+   • A tax ID is stored in the Sales Account collection as a character string consisting of three numbers, a hyphen, two numbers, a hyphen, and four numbers. The tax ID is stored in the Customer collection as a nine-digit integer.

# Forces

+   • Information structures cannot be changed—The structures used with each information collection cannot be changed (this is particularly true when the information originates from or is flowing to third parties, such as government agencies or existing or packaged applications).

+   • Information cannot be modified where it resides—The information nodes cannot restructure or modify the information directly (e.g., direct replication of the information cannot be applied).

# Solution

Use a mapping between the current structure and the intended structure to transform the information.

This restructuring could be done directly between the information nodes’ structures or via a canonical information structure. The choice depends on how much other processing needs to be done in addition to the restructuring.

Develop common restructuring routines for known types of data to ensure consistent application of the transformation.

# Consequences

# Benefits:

+   • Consistent representation of information collections is achieved in the target information node without requiring modification of the source information node.