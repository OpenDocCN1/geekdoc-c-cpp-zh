# Known Uses

Information modeling is a well-established practice for relational database construction, and is a primary activity in designing and developing information processing to store information collections. Usage includes the following:

+   - Integrating multiple applications that contain pieces of information collections
+   - Acquiring and merging (or consolidating) new data sources into existing information models
+   - Designing, developing, and integrating into a data warehouse, data mart, or Master Data Management system

There are many types of information models, such as the following:

+   - Entity-relationship data models are used to describe how information is persisted in a database or file.
+   - UML class diagrams are used to describe how information is structured in applications, information processes, and information services.
+   - An ontology model is used to describe the concepts and the relationships between them in a subject area.

# Related Patterns

An information model describes the structure of an INFORMATION ELEMENT or an INFORMATION ENTRY.

# Information Schema

![](bbox=[0.29, 0.635, 0.38, 0.695])

# Context

An organization is documenting its information architecture as part of a program to improve its information management.

# Problem

An information process needs to understand how the attributes within an information element are structured in order to process it correctly.

# Example

MCHS Trading wants to create a Reporting Hub that supports a range of management decisions based on orders, sales, and stock inventory.

Once the INFORMATION MODEL for the Reporting Hub is defined, it needs to be translated into a technical form usable by the information processes that will store information in the Reporting Hub and those that will report on the contents.