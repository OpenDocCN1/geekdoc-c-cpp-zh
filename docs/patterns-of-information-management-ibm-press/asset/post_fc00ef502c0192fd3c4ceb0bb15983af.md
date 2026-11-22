
Each project or standing team is responsible for reviewing, developing, and using the information identification resources that are relevant to its work. Over time, as more teams perform information identification, these information resources expand to cover all the key information used by the organization.

### Consequences

### Benefits:

- Information identification creates a comprehensive and consistent definition of the information requirements and provision within an organization. This enables the organization to assess the state of its information management and drive improvements. The sharing of information identification resources reduces duplicated effort and increases the consistency of information management across the organization.

### Liabilities:

- Information identification is only documentation. It must be maintained and used effectively to deliver value to the organization. Identifying, establishing, and maintaining the information identification resources takes time and requires commitment from both the business and IT parts of the organization to ensure this information is accurate and used where appropriate.

### Example Resolved

MCHS Trading begins to build up a picture of the information it needs to support its customer-centric activities by creating the following information identification resources:

- A SUBJECT AREA DEFINITION documents the semantics of customer information, including name, address, and tax ID.

- INFORMATION LOCATION resources are used to document the location of customer information in the information collections.

- Definition of the content, structure, and quality of the customer information is achieved through the INFORMATION MODEL and INFORMATION VALUES PROFILE pattern.

- The SEMANTIC TAGGING pattern is used to ensure that the sources and content of the customer information are appropriately connected to the SUBJECT AREA DEFINITION.

- During design and development of a new INFORMATION SUPPLY CHAIN, the INFORMATION FLOWS that send customer information are appropriately validated through the SEMANTIC MAPPING pattern.

As new information solutions are implemented, they use the previously established INFORMATION IDENTIFICATION resources and continue to extend it to cover more of the organization's information.

### Known Uses

Information identification is used in the requirements gathering phases of many IT projects. It is sometimes referred to as *metadata management*. An example of an implementation of metadata management is described in:

- * Metadata Management Using IBM Information Server, IBM Redbook, http://www.red-books.ibm.com/abstracts/sg247939.html?Open

### Related Patterns

Understanding what information is available, where it is located, and how it is managed is the first step to becoming an INFORMATION CENTRIC ORGANIZATION.

An INFORMATION GOVERNANCE PROGRAM makes extensive use of information identification resources.

## Defining Which Information to Manage and How

This group of patterns in Table 4.7 defines how to describe the type of information that your organization needs to manage.

The **SUBJECT AREA DEFINITION** pattern provides a specification of a subject area, or topic, that an organization is keeping information about. For example, customer, product, account, order, invoice, and payment are examples of subject areas.

The **VALID VALUES DEFINITION** pattern defines rules for the values stored in an attribute or group of related attributes. This definition is a specification for validation rules used when new information is introduced into an information supply chain.

The **INFORMATION CONFIGURATION** pattern describes how the IT infrastructure is configured to support the appropriate information management behavior. Using configuration rather than hard-coding this behavior creates faster time to value and results in a more flexible infrastructure.

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| | SUBJECT AREA DEFINITION | An organization wants to document details of the information it keeps about a particular topic. | Describe the types of information values associated with the topic; and link them to definitions of how they are structured and where they are used. |
| | VALID VALUES DEFINITION | An organization wants to maintain consistency in the values that are allowed in a particular attribute across multiple information collections. | Define a rule or set to characterize the valid values allowed for the attribute in an implementation independent format. Use this definition as a requirement for all projects that implement an information collection that includes this attribute. |
| | INFORMATION CONFIGURATION | An organization wants to be able to modify the way that information is managed on an ongoing basis. | Deploy configuration at each of the key points of variability in the information processes that control how the information is managed. Provide the ability for appropriate information users to change and redeploy this configuration to modify how the information is managed. |

## Subject Area Definition

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_167_0.png)

### Context

An organization is documenting its information architecture as part of a program to improve its information management.

### Problem

An organization wants to document details of the information it keeps about a particular topic.

This definition is focused on the semantics (meaning) of this information, rather than the implementation. The aim is to create something that the information users will understand and can agree that this is the type of information they need.

### Example

MCHS Trading is focusing on the management of its customer information. The first question it asks is: What type of customer information does it need?

### Forces

- Information requirements are unclear—The organization does not have a clear definition of the information needs of each group within the organization.
- Inconsistent definitions—Typically, each group has a slightly different set of requirements and/or terminology to describe its information needs and usage.
- Local coverage of information—Applications typically only store the subset of attributes that they need to perform their specific processing.
- Semantic drift and quality erosion—The meaning of terms, attributes, and information values gradually change over time. This change can occur at different rates in different parts of the organization.

### Solution

Describe the types of information values associated with the topic, and link them to definitions of how they are structured and where they are used.

This description of a topic area is called a subject area definition. It consists of terms with a textual definition describing what it means and where it is used. The terms may be classified into related groups and linked together to show related concepts, synonyms, and antonyms.

This subject area definition becomes the authoritative source of documentation for the terminology in use in the organization and a nontechnical view of the information needs of the organization.

### Consequences

### Benefits:

- The subject area definition clarifies the meaning of information required by the organization.

### Liabilities:

- Establishing and maintaining a subject area definition can be time consuming and requires commitment by the organization across and including business and technical teams.
- For a large organization, it may not be practical to create subject area definitions to cover all aspects of the organization’s information needs. In this case, they can be created gradually, focusing on the high-value information first and then adding to it as projects and the organization’s focus requires.

### Example Resolved

MCHS Trading creates subject area definitions for Customer Details, Product Details, and Order Details.

### Known Uses

There are a number of approaches to implementing a subject area definition in use today. The approach used by an organization depends on how formal a definition they need.

- **Glossaries**—A glossary is an alphabetically organized set of terms and their definitions. It can be used to create standard semantic definitions of the different types of attributes used by the organization. The attribute names used are based on the vocabulary used by people in the organization.
- **Taxonomies**—A taxonomy extends a glossary in that it provides a classification scheme around the terms and their definitions. With a taxonomy, it is possible to see how the attributes are related to the subject areas. It is consumable by both business and IT professionals.
- **Data dictionaries**—A data dictionary defines the meaning of the data fields implemented in databases, files, and messages. IT professionals use it to understand what values are stored in a particular repository.
- **Ontologies**—An ontology is a formal definition of the concepts and attributes in a subject area showing how they relate together. The ontology provides the most comprehensive view of the types of information that an organization wants to store. It must be created by ontology modeling experts and can become quite complex if its scope is large. The most useful ontologies typically only cover a small number of subject areas because this is about as much complexity that a person can comprehend.

### Related Patterns

**INFORMATION LOCATION** provides an approach to defining the location of information within the information nodes.

**INFORMATION MODELS** define structures for the **INFORMATION ELEMENTS** that store information about the subject area.

**SEMANTIC INTEGRATION** is a solution pattern that shows how an ontology can be used to drive a federated style of information integration.

## Valid Values Definition

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_169_0.png)

### Context

An organization is documenting its information architecture as part of a program to improve its information management.
