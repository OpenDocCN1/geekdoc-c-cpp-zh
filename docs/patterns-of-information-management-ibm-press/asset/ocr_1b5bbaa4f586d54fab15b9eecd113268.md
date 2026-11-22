# Problem

An organization does not understand the relationship between attributes in two different data payloads.

The relationship of business or semantic terms to data elements is not well understood or does not provide sufficient insight in identifying and mapping information along the information supply chain.

# Example

MCHS Trading is integrating account, demographic, and customer information from the Stores systems into its Customer Hub for downstream reporting. There are inconsistencies in data content and format across the systems and the developers of the Customer Hub do not understand which fields relate to which other fields. Without clear semantic relationships across data, prior projects have seen the following:

+   - The ACMNM field in the Account table was interpreted as a middle name field when it actually contains maiden name, resulting in incorrect customer names and failed attempts to correctly match customer data.
+   - The ACXDT field in the Account table was interpreted and used as the account creation date when it is actually the account cancellation date.
+   - The ACTID field in the Account table was interpreted as a customer ID when it is actually the tax identifier and incorrectly mapped to the customer ID in downstream systems.

# Forces

+   - Information governance—Information governance is a priority for the organization.
+   - High cost/risk—Incorrectly mapped data because of semantic mismatches in an information supply chain has a cost or risk to the business in the design, development, delivery, or management of that supply chain.
+   - Information requirements are unclear—The relationship or mapping of the business semantics is not well understood in its relationship to the information supply chain.

# Solution

Use semantic tagging to guide the mapping process.

Discover semantic mappings based on similarity of related terms, lexically similar meta-data, data element relationships, and data lineage relationships. Apply additional semantic mappings across the discovered relationships.