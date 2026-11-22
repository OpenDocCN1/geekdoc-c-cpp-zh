![](bbox=[0.105, 0.132, 0.925, 0.288])

# Figure 5.6 Local Information Services

# Example Resolved

The login information process calls the verify customer information service that, in turn, calls the customer details information collection to retrieve the stored details about the customer. The login process then compares the results with the input from the customer and acts accordingly.

# Known Uses

Local information services are interfaces that are private to the information processes within the local information node. An information node may be implemented with multiple server processes. For example, it could be implemented with an application server and a database where the processes may be making network requests to access the stored information. However, only the locally hosted information processes need to be changed when the information service changes.

# Related Patterns

This is an information access implementation pattern for an INFORMATION SERVICE.

Local information services patterns are used in localized provisioning patterns, such as USER PRIVATE PROVISIONING and APPLICATION PRIVATE PROVISIONING.

# Remote Information Service

![](bbox=[0.455, 0.752, 0.545, 0.802])

# Context

An information process is using an information service. How is this information service accessing the information from the information collections?

# Problem

The information requested by an information process is stored in a different information node.