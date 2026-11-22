+   - Rules for ordering must be maintained and may not readily respond to changing business conditions.

# Example Resolved

In the case of MCHS Trading's Stores system, the distribution is modified to perform an ordered sequence of events: first, generating the customer information in the Customer Hub; then, generating the loyalty card information in the Accounting system. This resolves the issues in the Accounting system.

# Known Uses

Information flows describe how information moves from one information collection to another. The technology that supports them may be an ETL engine, a messaging engine, or an ESB. Usage includes the following:

+   - Distributing or broadcasting information to multiple destination information collections such as APPLICATION NODES
+   - Populating and maintaining information collections stored in an INFORMATION WAREHOUSE, INFORMATION MART, or INFORMATION ASSET HUB
+   - Transforming and delivering messages from incoming information nodes to operational APPLICATION NODES

# Related Patterns

Information flows are used to implement INFORMATION PROVISIONING. They work with INFORMATION PAYLOADs and include provisioning INFORMATION PROCESSES that execute in an INFORMATION BROKER. These information processes may store intermediate results in a STAGING AREA and use LOOK-UP TABLES to transform values. The information processes may also include INFORMATION REENGINEERING, INFORMATION GUARD, and INFORMATION PROBE patterns as steps within their implementation.
The INFORMATION IDENTIFICATION patterns can provide information on the structure of information in each information node used in the information flows.

# Independent Distribution

![](bbox=[0.36, 0.79, 0.48, 0.85])

# Context

An organization is designing how information should flow between information collections located in different information nodes.

# Problem

Information needs to be distributed to different downstream nodes on different schedules.