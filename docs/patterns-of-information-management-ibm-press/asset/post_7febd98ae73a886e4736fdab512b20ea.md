
- There are many packages that create information stores. The result is that information workers can create private information stores that are unmanaged. This is fine for non-critical or information for personal use. But there is always a danger that parts of the organization may become dependent on this private information store that could be vulnerable to loss or theft. See the USER PRIVATE PROVISIONING pattern for more details on this liability.

### Example Resolved

The MCHS manager has a private information store to keep the draft documents. They are added to a shared repository when they are ready to be shared.

### Known Uses

Information stores are typically implemented using database servers or file systems.

### Related Patterns

The INFORMATION MART, INFORMATION CUBE, STAGING AREA, LOOK-UP TABLE NODE, INFORMATION MIRROR STORE, INFORMATION EVENT STORE, OPERATIONAL STATUS STORE, and INFORMATION MINING STORE are all specialized forms of information store.

## Information Mart

### Context

An organization requires an information process to support one of its activities. This information process is using information.

### Problem

A group within an organization needs its own source of historical information to match its reporting needs.

### Example

MCHS Trading's Reporting Hub maintains the relationships between customers and the products they buy. Some of the management reports need to see customers by segment and the products they buy. Others need to focus on product categories and the buying trends within these categories. Essentially, the information behind each of these reports is the same. However, the way the values are rolled up and structured is very different.

### Forces

- Specialized information collections are the fastest—Information collections designed specifically for an information process, and stored locally in the same information node as the information process, typically provide the fastest access to the information for the information process.
- Information copies add cost—Every copy that is made of some information values costs money to store and maintain.
- Inline transformation is transient—If transformed information is not stored, then the transformation must be redone each time the information is needed in that format. This makes sense if the information values are changing rapidly. However, when the information values are fairly static, collating and reformatting the set of information values on the fly over and over again is inefficient.
- Inconsistent terminology for the same information—Different parts of an organization may use inconsistent terminology from each other. This terminology difference may derive from a different heritage, skill sets, or decentralized operation.

### Solution

Create a dimensional view of the historical information to suit the reporting needs of the group.

A dimensional view is one particularly suited to reports. It stores the main facts of the report in the core database table and then links off to tables that provide supporting information.

For example, an information mart for reports about orders would have a core table where each row contained the essential information about an order. This row would include the customer identifier, number of items, value, date of the order, date it was fulfilled, identifier of warehouse that shipped the goods, and so on. Linking off of this core table would be customer details relating to each referenced customer identifier. Similarly, there would be a table of warehouse details for each warehouse identifier.

Figure 5.42 shows how the information mart interacts with other information nodes.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_372_0.png)

Figure 5.42 Interaction of an information mart with other information nodes.

The numbers on the diagram in Figure 5.42 refer to these notes:

- 1. This is the information mart.
- 2. An INFORMATION BROKER provisions the information mart from other information nodes such as an INFORMATION WAREHOUSE. The information broker will extract the appropriate subset of the information and transform it into the desired format for the consumers of the information.
- 3. One or more information nodes (running, for instance, the INFORMATION REPORTING PROCESS) use the information from the information mart.

### Consequences

### Benefits

- The information mart provides information to the information workers in the form they need it. It can also serve as a historical record for the organization if it does not have an INFORMATION WAREHOUSE.

### Liabilities

- The information workers should not update the information mart. It should have reference usage by the business processes and only be updated via the information provisioning processes of the information supply chain.

### Example Resolved

The Reporting Hub has information marts that store the information in the appropriate format for each of the reports.

### Known Uses

The information mart pattern is describing what is often referred to as a data mart, a structure related to an information (or data) warehouse. The dimensional structures are either called Star Schemas or Snowflake Schemas and are commonly described in books about data warehousing and business intelligence.

### Related Patterns

Information marts have information collections with REFERENCE USAGE (that is, they are read-only). They are refreshed periodically using MIRRORING PROVISIONING. INFORMATION CUBES are specialized information marts for ad hoc analysis. Information marts often store subsets of information extracted from an INFORMATION WAREHOUSE.

## Information Cube

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_373_0.png)

### Context

Some activities require thought and ad hoc analysis. An individual needs to look at the evidence and come to a conclusion. Often information that is correlated in multiple dimensions is needed to fully understand the situation.

### Problem

An information user needs to analyze multiple dimensions of correlated information.

### Example

MCHS Trading would like to do some what-if analysis on the mix of products available through each channel. It wants a set of information collections that covers its customers, the products they buy, through which channel, and when. The Reporting Hub has this information, but the structure of the data is not ideal for this type of analysis. In addition, MCHS Trading wants to make changes to some of this data to understand how changes in its product offerings could affect sales.

### Forces

- Correlating information requires quality information—Particularly when it comes from multiple sources.
- Specialized information collections are the fastest—Information collections designed specifically for an information process, and stored locally in the same information node as the information process, typically provide the fastest access to the information for the information process.
- Information copies add cost—Every copy that is made of some information values costs money to store and maintain.

### Solution

Create a snapshot of the desired information and store it in a cube structure where the information attributes can be referenced as a point, or a series of related points.

An information cube node hosts the cube structure and also provides analytics capabilities to enable an information user to experiment with different views of the information.

Figure 5.43 shows the information cube interacting with other information nodes.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_374_0.png)

Figure 5.43 Interaction of an information cube with other information nodes.

The numbers on the diagram in Figure 5.43 refer to these notes:

- 1. This is the information cube.
- 2. An information broker provisions the information cube from information that typically comes from an INFORMATION WAREHOUSE or an INFORMATION MART.
- 3. The information user can access and experiment with the information once it is loaded.

### Consequences

### Benefits

- The user of the information cube is able to quickly extract information from different perspectives to understand a complex situation.
