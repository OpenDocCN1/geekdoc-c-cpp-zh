# # Information Lineage

![](bbox=[0.355, 0.125, 0.445, 0.175])

# ## Context

An organization is using the information it is managing and wants to assess its content.

# ## Problem

An organization does not know where data located in an information store could have come from.

Existing data flows and relationships are not well understood or do not align with expected flows.

# ## Example

MCHS Trading is attempting to understand the flow of data from the Stores systems as it builds its Customer Hub for downstream reporting. However, the lineage into the Order, Inventory, and Shipping systems is not recorded. Therefore, they cannot readily establish the following:

+   - Which fields are used to drive order fulfillment?
+   - Which customer data has precedence in the order?
+   - What is the origin of data on business reports?
+   - Which fields are critical to the upcoming Customer Hub and reporting initiatives?

# ## Forces

+   - **Information governance**—Information governance is a priority for the organization.
+   - **High cost/risk**—Incorrectly applied data in an information supply chain has a cost or risk to the business in the design, development, delivery, or management of that supply chain.
+   - **Poorly understand information flows**—The flow and relationship of the data in and across each system in the information supply chain is not well understood or is no longer correctly described.

# ## Solution

Review design documentation, metadata, and existing system configuration and behavior to build up a picture of the information supply chain to the information store.

Incorporate existing information supply chains into a metadata collection and review the associated data lineage. Discover underlying information flows and relationships, including information store and data mapping. Identify those data domains and elements that should be profiled and monitored.