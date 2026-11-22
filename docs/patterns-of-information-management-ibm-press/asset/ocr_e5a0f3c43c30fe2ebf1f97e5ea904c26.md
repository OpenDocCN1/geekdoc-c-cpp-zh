# Known Uses

This pattern is used whenever it is possible to centralize information and publish read-only copies to other systems that need the information stored locally.

It is also used to populate an INFORMATION WAREHOUSE and related INFORMATION MARTS and INFORMATION CUBES.

# Related Patterns

The CENTRALIZED MASTER information solution uses the cascading information supply chain.

# Hub Interchange Information Supply Chain

![](bbox=[0.6, 0.36, 0.75, 0.4])

# Context

An organization needs to process information in order to fulfill its purpose. How is the flow of information coordinated throughout the organization's people and systems?

# Problem

Information that has distributed ownership among peer organizations must be managed and shared.

This means that information from the same subject area is located in a variety of information nodes owned by different parts of the organization. This information must be collated and distributed as a consistent view of information among these information nodes.

# Example

Loyal and satisfied customers are a key reason MCHS Trading has been so successful over the years. However, the rising number of channels that provide service to their customers has led to a fragmentation of information about their customers. How do they enable the different channels to continue to operate independently while sharing a consistent view of their customers?

# Forces

+   - Unsuitable formats—The format of the same information in different information nodes is typically different.

+   - Different scopes and coverage—The scope and coverage of the information collections in each information node is probably different. Note: Scope and coverage are concepts covered in the INFORMATION COLLECTION patterns.

+   - Inadequate availability—The availability of the different information node will vary because the operating times of different parts of the organization are different.