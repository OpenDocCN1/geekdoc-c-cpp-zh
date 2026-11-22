
## Example Resolved

MCHS Trading creates a new information node called Order-Tracking, which is an INFORMATION ACTIVITY HUB. This has an information collection that records the order status. The order-processing information processes use the information services provided by Order-Tracking to record the work they are doing to process an order.

Figure 9.6 shows the calls into Order-Tracking as orders are processed. New orders from E-Shop, Stores, and Mail-Shop are passed to Order-Tracking. It synchronizes the customer details with the Customer Hub before passing the request on to the Shipping application. Shipping sends the goods on to the customer and, once the order is complete, sends the request on to Invoicing. When the status of the order changes in either Shipping or Invoicing, these applications call Order-Tracking to record the latest status.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_625_0.png)

Figure 9.6 Tracking the status of a customer's order.

Once the Order-Tracking information node is in place, it is possible to support new information processes such as Cancel Order, which is located in the Customer-Care information node. See Figure 9.7.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_626_0.png)

Figure 9.7 Cancel Order implementation calling Order-Tracking.

## Known Uses

Status tracking using state machines is a common approach to understand a distributed activity that is being coordinated with messages—for example, in an Enterprise Application Integration (EAI) approach.

## Related Patterns

The INFORMATION ACTIVITY pattern describes the characteristics of information that describes a business activity. The INFORMATION EVENT pattern describes the characteristics of an event. The distributed activity status pattern is useful for monitoring a business transaction that is implemented with DAISY CHAIN PROVISIONING.

## Semantic Integration

### Context

An information centric organization is concerned with the efficient and accurate use of information.

### Problem

An organization needs to ask questions at multiple levels of abstraction about information located in a variety of information collections.

They need the ability to make ad hoc queries using keywords from the problem domain and have them translated into queries on the distributed information.

## Example

MCHS Trading has many physical sites. These are the physical stores, warehouses, and distribution centers. Table 9.4 summarizes the United Kingdom operation.

Table 9.4 Physical Sites Operated by MCHS Trading

| Headquarters | Warehouses | Distribution Centers | Stores |
| :--- | :--- | :--- | :--- |
| Milton Keynes | Birmingham | Aberdeen | Aberdeen |
| | Edinburgh | Bristol | Bath |
| | Reading | Glasgow | Cambridge |
| | | Leeds | Chichester |
| | | Nottingham | Edinburgh |
| | | Plymouth | Glasgow |
| | | | Guildford |
| | | | Liverpool |
| | | | London, Islington |
| | | | London, Knightsbridge |
| | | | Manchester |
| | | | York |

The sites vary in size and each site will have appropriate types of facilities depending on their use. Most sites operate reasonably autonomously for local IT systems supporting their work. There is a small team at headquarters that is responsible for the management of these sites. How does this team manage the information it needs about these physical sites? Examples of their information requirements include questions such as which sites are close to one another, or could share facilities, or provide back up if something fails?

## Forces

- Information is stored for a particular purpose—This purpose provides a specialized context for the information that is typically reflected in the information services that surround it.

- Information about the same subject area may be distributed—The information services around each specific information collection may not be consistent with one another because they are probably targeted for different groups of information processes.

- Distributed information may be inconsistent—This makes it hard to match values from different information collections.

## Solution

Create an ontology model to describe the question subject area and map it to the information collections using information services. Use the ontology to identify the information required to answer the questions.

An ontology model is a description of the concepts in a subject area, the relationships between these concepts, and links to instances of the concepts. The ontology includes “composed-of” relationships and “is-a” relationships, plus concepts can have attributes associated with them.

At the leaf nodes of the ontology model are the instances—the actual information. These can be

- Literal values, enabling the ontology to include information not stored elsewhere.

- Information values copied from existing INFORMATION COLLECTIONS. These need to be kept synchronized with the changing information values in the original information collections.

- INFORMATION LINKS to individual INFORMATION ENTRIES in existing information collections. The information values are extracted in real time when the ontology instance is accessed. The links must be kept up to date as information entries are added and removed.

- A query to dynamically retrieve the information values from the existing information collections when the ontology instance is accessed.

The information values are needed in the ontology model to enable inferencing to take place. That is, the navigation of the ontology model to locate instances that match a complex query. The approach on how these values are supplied depends on the volume and volatility of the information values in the organization’s other information collections.

Figure 9.8 illustrates this solution.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_629_0.png)

Figure 9.8 The ontology model and how it relates to information values.

## Consequences

### Benefits:

- This approach provides a rich and flexible query interface to distributed information. It is effectively adding relationships between disparate information collections based in knowledge of the subject area.

### Liabilities:

- This solution does not fix incorrect and incomplete information values. It is just linking them together.

- Ontology models can quickly become incomprehensible. The successful ones are very targeted to a single subject area.

- The semantic layer must be kept synchronized with the information collections it is federating together. This task grows as more information values are copied into the ontology to enrich the query capability.

## Example Resolved

MCHS Trading creates an ontology model that describes the physical sites, where they are located, the facilities they contain, and the different government agencies and business partners engaged for different regions and aspects of their operation.

With this ontology, MCHS Trading is able to ask questions such as:

- Which of our physical sites do the South East England Health and Safety Authority regulate and what type of site are they?

- Which of our Scottish sites have a backup generator?

The ontology locates the instances of interest and then queries are made on the other information collections to drill into more detail.

## Known Uses

This approach to integration is experimental. There are a small number of implementations in progress that are showing good results over small ontology models. The w3 standards, Web Ontology Language (OWL) and Resource Description Framework (RDF), are the most common languages used for specifying the ontology model. Queries are expressed in the SPARQL query language. Open Services for Lifecycle and Collaboration (OSLC) links are often used to implement information links in the ontology instance when OWL/RDF are in use because OSLC provides a URL reference for the information entry it refers to, plus operations to extract the values from the information entry.

## Related Patterns

The ontology model in this solution is an example of a sophisticated VIRTUAL INFORMATION COLLECTION. The SUBJECT AREA DEFINITION pattern describes how to document a subject area. The SINGLE VIEW INFORMATION SUPPLY CHAIN pattern describes a useful approach to supply information to this solution. The INFORMATION LINK pattern describes the linking of information entries from different information collections.

## Partner Collaboration

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_630_0.png)

### Context

An information centric organization is concerned with the efficient and accurate use of information.

- 1. http://www.w3.org/TR/owl-features/
- 2. http://www.w3.org/TR/rdf-primer/
- 3. http://www.w3.org/TR/rdf-sparql-query/
- 4. http://open-services.net/resources/tutorials/oslc-primer/what-is-oslc/
