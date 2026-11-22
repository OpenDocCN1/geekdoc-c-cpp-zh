# Related Patterns

Information collections playing the hybrid usage are synchronized with other information collections using either the PEER PROVISIONING or the HIERARCHICAL INFORMATION SUPPLY CHAIN patterns.

# Sandbox Usage

![](bbox=[0.27, 0.25, 0.34, 0.29])

# Context

Information collections are storing information throughout the information supply chain. Some information collections will store the same type of information and need to be synchronized. You want to understand the best way to keep them synchronized. This is dependent on the behavior of the information processes using it.

# Problem

A group of related information processes used for a project needs to make experimental changes to the organization's information.

# Example

MCHS Trading would like to do some what-if analysis on the mix of products available through each channel. It wants a set of information collections that covers its customers, the products they buy, through which channel, and when. The Reporting Hub has this information but the structure of the data is not ideal for this type of analysis. In addition, MCHS Trading wants to make changes to some of this data to understand how changes in its product offerings could affect sales.

# Forces

When information is shared among multiple information processes, each information process is affected by the work of the others. While an information process is partway through a set of related updates, the affected information entries are typically locked so the other information processes do not see the partially completed changes. This works well for changes that take a few seconds. Anything longer than that needs an alternative approach.

# Solution

Commission and provision a set of information collections that is suited to support the needs of the project. During the project, the team is able to run the workloads and make the changes to the information as and when they need to. At the end of the project, these information collections are deleted.

Information collections that are provisioned for a specific experimental project are playing the sandbox usage. These information collections help to isolate the project's information processes, which may be creating fluctuating workloads, from the regular production workloads. See