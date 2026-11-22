
- INFORMATION VALUES PROFILE software that includes automated data classification tags the fields in the metadata collection with rough detail: The ACXDT field in the Account table is a Date; the ACNMM field in the Account table contains Mixed Text; the ACTID field in the Account table contains a high percentage of tax identifiers, specifically Social Security numbers.
- Data analysts use the metadata collection, including the detailed analysis from an information values profile, to conduct a data-driven tagging and annotation to ensure greater accuracy in semantic tagging.
- Data stewards add labels to both the business glossary and known assets to facilitate further semantic tagging, and assign assets to glossary terms: The ACXDT field is assigned to the Account Cancellation Date term; the ACNMM is assigned to the Account Maiden Name term as well as the Account Password Reset term given the additional data present; and the ACTID field is assigned to the Account Tax Identification term.

## Known Uses

Information identification is a primary activity in managing information collections and moving data from one information collection to another. Usage includes the following:

- Integrating multiple applications that contain pieces of information collections
- Acquiring and merging (or consolidating) new data sources
- Populating and maintaining information collections stored in a data warehouse, data mart, or Master Data Management system
- Transforming and delivering messages from incoming information nodes to operational applications

## Related Patterns

The SUBJECT AREA DEFINITION, INFORMATION LOCATION, and INFORMATION VALUES PROFILE patterns can provide information on which data to tag with appropriate semantics. The SEMANTIC MAPPING pattern can apply additional semantic tags through mapping relationships or can leverage semantic tags to determine mapping relationships.

## Semantic Mapping

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_183_0.png)

## Context

An organization is designing how information must flow along an information supply chain.

## Problem

An organization does not understand the relationship between attributes in two different data payloads.

The relationship of business or semantic terms to data elements is not well understood or does not provide sufficient insight in identifying and mapping information along the information supply chain.

## Example

MCHS Trading is integrating account, demographic, and customer information from the Stores systems into its Customer Hub for downstream reporting. There are inconsistencies in data content and format across the systems and the developers of the Customer Hub do not understand which fields relate to which other fields. Without clear semantic relationships across data, prior projects have seen the following:

- The ACMNM field in the Account table was interpreted as a middle name field when it actually contains maiden name, resulting in incorrect customer names and failed attempts to correctly match customer data.
- The ACXDT field in the Account table was interpreted and used as the account creation date when it is actually the account cancellation date.
- The ACTID field in the Account table was interpreted as a customer ID when it is actually the tax identifier and incorrectly mapped to the customer ID in downstream systems.

## Forces

- Information governance—Information governance is a priority for the organization.
- High cost/risk—Incorrectly mapped data because of semantic mismatches in an information supply chain has a cost or risk to the business in the design, development, delivery, or management of that supply chain.
- Information requirements are unclear—The relationship or mapping of the business semantics is not well understood in its relationship to the information supply chain.

## Solution

Use semantic tagging to guide the mapping process.

Discover semantic mappings based on similarity of related terms, lexically similar meta-data, data element relationships, and data lineage relationships. Apply additional semantic mappings across the discovered relationships.

## Consequences

### Benefits:

- The semantic mappings may be used as a resource in establishing the connections between information and data elements in the design and development of the information supply chain.
- Once the semantic mappings are created, they should be regularly reviewed for updates as systems, data, and semantics change over time.

### Liabilities:

- If there are many different terms and information nodes within the information supply chain, the burden of creating and managing semantic tagging necessary for semantic mapping can be high.
- Establishing and maintaining a metadata collection of information terms for use in semantic mapping can be time consuming and requires commitment by the organization across and including business and technical units.

## Example Resolved

In the case of MCHS Trading's integration of account, demographic, and customer information from the Stores systems into its Customer Hub for downstream reporting. MCHS data analysts have utilized the SUBJECT AREA DEFINITIONS and associated assets tagged with the terms in a metadata collection to enhance their mapping process:

- Data analysts and data stewards have tagged the ACMNM field in the Account table as maiden name in their metadata collection.
- The ACXDT field in the Account table is tagged as the account cancellation date.
- The ACTID field in the Account table is linked to the tax identifier with annotations to indicate it is not for use as a customer identifier.
- Data analysts use SEMANTIC MAPPING as part of their mapping specification process to discover similar fields with the same semantic tag in the new Customer Hub and the Reporting Hub.
- Where fields are not yet semantically tagged, the data analysts use the results from an INFORMATION VALUES PROFILE to review data contents and formats, explore overlaps across data sources, and suggest or recommend additional semantics in the SUBJECT AREA DEFINITIONS of the metadata collection.
- Where fields are linked in the mapping specification but only one of the fields contains the SEMANTIC TAGGING, the data analysts push the linkage into the metadata collection as new SEMANTIC MAPPING.
- The mappings created and captured in the metadata collection establish INFORMATION LINEAGE patterns, which enable more semantic mapping in the future.

## Known Uses

Information identification is a primary activity in managing information collections and moving data from one information collection to another. Usage includes the following:

- Integrating multiple applications that contain pieces of information collections
- Acquiring and merging (or consolidating) new data sources
- Populating and maintaining information collections stored in a data warehouse, data mart, or Master Data Management system
- Transforming and delivering messages from incoming information nodes to operational applications

## Related Patterns

The SUBJECT AREA DEFINITION, INFORMATION LOCATION, and INFORMATION VALUES PROFILE patterns can provide information on which data to tag with appropriate semantics.

The SEMANTIC TAGGING pattern can apply semantics to data through automated classification or discovery or via direct assignment, which can then be used to achieve SEMANTIC MAPPING.

The INFORMATION VALUES PROFILE pattern can add additional data elements, including detail on content and structure to the process of SEMANTIC MAPPING.

The information identification pattern INFORMATION LINEAGE can indicate where other occurrences of the same data exist, even where the field names differ, or where the data comes from or goes to, based on current process flows.

## Different Reports About Information

This final group of patterns shown in Table 4.10 covers different types of reports on the organization's information.

Table 4.10 Information Identification Patterns for Reports

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | INFORMATION VALUES REPORT | An organization wants to review the values of some of its information. | Create a report that shows the information values of interest, typically with related summaries and metrics. |
