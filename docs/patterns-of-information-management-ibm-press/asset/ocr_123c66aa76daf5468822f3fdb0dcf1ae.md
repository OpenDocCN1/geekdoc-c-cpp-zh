![](bbox=[0.13, 0.12, 0.89, 0.28])

Figure 8.2 An information reengineering step in an information process.

# Consequences

# Benefits:

+   - Information can be shared and synchronized between different information nodes.
+   - Information collections are enriched with associated and relevant information.
+   - Reengineering information dynamically whenever it is moved along the information supply chain means the information nodes are free to structure their information collections to suit their internal needs.

# Liabilities:

+   - In reengineering information, there is the possibility that information may be lost, incorrectly transformed, or misapplied in the destination information node. The INFORMATION IDENTIFICATION patterns provide valuable guidance to the developer of an information reengineering step on how to work with the information.
+   - If there are many different information flows within the information supply chain, the burden of information reengineering can be high.

# Example Resolved

In the case of MCHS Trading's movement of Stores Account information into the Customer Hub, the bulleted activities are implemented as part of an INFORMATION PROCESS that is implementing an INFORMATION FLOW.

+   - Customer information, including name, address, and tax ID must be extracted from the Stores information collection.
+   - The customer name and address must be parsed and standardized to useful formats with separate fields, including first name, middle name, last name; and house number, directional value, street name, and street type using a STANDARDIZE DATA pattern.