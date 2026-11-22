+   - Populating and maintaining information collections stored in a data warehouse, data mart, or Master Data Management hub
+   - Transforming and delivering messages from incoming information nodes to operational applications

# Related Patterns

The information identification patterns—SUBJECT AREA DEFINITION, INFORMATION VALUES PROFILE, and SEMANTIC TAGGING—can supplement the location definition.

# Semantic Tagging

![](bbox=[0.37, 0.345, 0.46, 0.39])

# Context

An organization is designing how information must flow along an information supply chain.

# Problem

*An organization does not understand the meaning of the attributes within a data payload.*

The business or semantic context of the data elements is not well understood or does not align with expected content.

# Example

MCHS Trading maintains an information collection for Account data as part of the Stores system with associated customer information where there may be multiple accounts based on unique store location for any given customer. The system is an older application and while different individuals have understood the use of certain fields over time, the field names are quite cryptic and many individuals familiar with the system have left the organization. Aside from sporadic emails, there is nothing to connect the fields with their actual purpose. Even information found through data profiling may quickly be lost, such as the following:

+   - The ACXDT field in the Account table does contain dates, but only contains dates when the associated Account status field equals 'Canceled' indicating this is the Account Cancellation date.
+   - The ACMMN field in the Account table contains a mixture of names, cryptic 8-character alphanumeric values, and questions. This information not only needs to be segregated, but likely falls under new governance and data privacy requirements.
+   - The ACTIDT field in the Account table does contain tax identifiers though in a mixture of formats as well as many default values and other duplicated values, which must be accounted for in subsequent usage.