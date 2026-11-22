# # Example Resolved

MCHS Trading's E-Shop application incorporates INFORMATION SERVICES that work with local INFORMATION COLLECTIONS and those that can invoke remote INFORMATION SERVICES to obtain information from remote INFORMATION COLLECTIONS.

# # Known Uses

This pattern describes the use of information services as commonly incorporated within service oriented architectures (SOA) and applications built using such architectures.

# # Related Patterns

The INFORMATION SERVICES patterns describe the types of implementations utilized within the provisioning pattern.

# # Linked Information Provisioning

![](bbox=[0.49, 0.41, 0.61, 0.45])

# # Context

How is information supplied to an information process?

# # Problem

Data from distributed sensors and probes is required to support an information process.

An entry in a specialized information node needs to pass its information to another (possibly remote) information collection.

# # Example

The MCHS Trading warehouses receive product stock from various suppliers. The warehouses have implemented bar-code scanners to record the shipments received and reduce manual error. The bar-code scanners have limited memory and storage and cannot serve as INFORMATION NODES that house INFORMATION COLLECTIONS, though they link to an INFORMATION NODE that does log all transactions. MCHS Trading needs to connect this information to other applications.

# # Forces

+   • Minimal information storage—Sensors, probes, and related devices receive and transmit information in high frequency, but may not support storage of significant amounts of information.

+   • Difficulty integrating with other systems—Sensors and similar devices have unique operating systems and may not readily connect with other systems or applications.