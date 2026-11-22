
## Information Link

### Context

The way an information element is managed depends on what it represents and how it is used.

### Problem

An organization needs to be able to link together information entries from different information collections.

The information collections may be together hosted on the same information node, or distributed across different information nodes.

### Example

MCHS Trading has an Order-Tracking information node that stores an information collection of in-flight orders. Each information entry in this information collection represents details of an order. The information entry needs to link to details of the customer (stored in the Customer Hub) and the products ordered (stored in the Product Hub).

### Forces

- Independent life cycles—The maintenance of information entries in different information collections is independent of one another.
- Broken links—If an information entry is deleted, all of the other information entries that have links to it now point to missing information.
- Link-based queries—An information service is required to retrieve the information values from the information entry that is referred to in the information link.

### Solution

Create a reference for the information entry and an information service that is able to return the values from the information entry on request.

An information link is an attribute in an information entry. It contains enough information about the linked to information entry to enable an information process to retrieve the information from a well-known service. Either the original information process that requested information from the information collection, or a new information process triggered by access to the information collection is responsible for retrieving the information values from the information entry.

### Consequences

### Benefits:

- Information links enable the latest information to be linked together and hence reduce the need to copy information into multiple information collections.

### Liabilities:

- Information links can be broken when information entries are moved or deleted.
- An information link implies there is an information service that can retrieve the information values for an information entry based on the values stored in the information link. The values are only available if the information node hosting the information service is running.

### Example Resolved

The information keys for the appropriate customer and the product details are used to implement the information links.

### Known Uses

Information links are typically implemented using information keys. An information link typically contains the information key of the information entry being linked to and the code of the information processes that use the information link know which information service to call in order to get further details.

There is a semantic web standard called Open Services for Lifecycle and Collaboration (OSLC) that provides explicit mechanisms for supporting distributed information links. Each information entry is represented as a uniform resource locator (URL) that points to a service provider that can serve up the information values for that entry. The information link simply calls the URL to get the information. This has the advantage that the information service logic is not hard-coded into each information process that uses the link. However, it does require stable URLs and so server names and IP addresses should not be used in the URLs. The URLs should have logical names that are resolved by a directory service.

### Related Patterns

INFORMATION KEYS provide unique identifiers for information links.

The SEMANTIC INTEGRATION information solution makes extensive use of information links.

## Information Metric

### Context

The way an information element is managed depends on what it represents and how it is used.

### Problem

An organization needs information to understand how well it is performing.

Many organizations are judged on the profit they make and the confidence that they will continue to make that profit going forward. The way this confidence is measured is not an exact science, but investors and managers look for indicators that suggest whether the organization is growing or shrinking; has unmanaged risks; is operating legally and ethically; is in a stable, growing, or diminishing market; and more intangible aspects such as public perception.

The information systems need to produce the right information to enable people to assess these indicators.

### Example

MCHS Trading is unsure how well it is performing in terms of customer growth and existing customer satisfaction.

### Forces

- Some information is mandatory—Many regulations stipulate what type of information must be produced to demonstrate compliance.
- Information may be combined from multiple sources—Some metrics require calculations based on information gathered from multiple sources.

### Solution

Maintain the results of calculations that indicate how well the organization is performing.

These results are recorded information indicators. These information elements record the time the calculation was made, the parameters used, the calculation used (such as the model or formula), and the results. Sometimes the parameters are complex and include a large volume of information, in which case the indicator may just contain a reference to the parameter information.

### Consequences

### Benefits:

- Defining indicators and then recording and tracking these values creates a focus on the performance of the organization.

### Liabilities:

- When people realize they are being measured on particular criteria, they change their behavior—which can have both positive and negative consequences.

### Example Resolved

MCHS Trading has decided to maintain the following information indicators to understand how well it is serving its customers:

- A count of the number of new customers who have registered with either their loyalty card or their Internet shop, E-Shop
- The average number of orders each customer is making
- A segmentation of how many customers have not made an order in the last month, in the last 6 months, in the last year
- The percentage of packages delivered without incident
- The level of satisfaction recorded by customers on receipt of their orders
- The ratio of ordered goods to returned goods

These indicators, and how they trend over time, will help MCHS Trading to assess how well its business is performing.

### Known Uses

Information metrics provide key information for business intelligence applications such as management reporting. They are also known as Key Performance Indicators or Key Predictive Indicators—both shortened to KPI.

Analytical processes often generate information metrics called scores.

### Related Patterns

INFORMATION PATTERN DETECTING PROCESSES often calculate information metrics.

INFORMATION REPORTING PROCESSES often consume information metrics.

The ROLL UP INFORMATION SUPPLY CHAIN can provide information for a new information metric:

## Information Code

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_159_0.png)

### Context

The way an information element is managed depends on what it represents and how it is used.

### Problem

An information attribute has a fixed set of valid values that need to be efficiently stored and verified.

### Example

A customer’s name includes a courtesy title, such as Mr, Mrs, Miss, or Dr. How is the value for courtesy title stored in Mail-Shop’s order details information collection?

### Forces

- The set of valid values changes over time.
- The valid values need to be displayed in drop-down menus for information users to select.
- The valid values may need to be displayed in different languages for different audiences.
- Each information node may implement a different set of valid values for an attribute in its information collections.

### Solution

Use a code value for each of the valid values. The code value is stored and translated into a string format when it is displayed to a person.

An information code is defined as a small number of attributes. The first attribute is the code value and the other values are various string representations of that code value. The information code definitions are stored in their own information collection with the code value as the primary key.

The code value is stored in information collections that are using the information code for one of its attributes.

The information processes that consume an attribute containing the code value are written in a generic fashion to access the information code definition and use the values it contains. This avoids hard-coding the values in the information process logic.

### Consequences

### Benefits:

- Using an information code definition simplifies the maintenance of the valid values because they can be maintained by updating the information collection rather than having to change the display and validation code.

### Liabilities:

- When information flows between information collections that are using information codes, the code values need to be translated from the set used in the source to the set used in the destination. This process is called transcoding.

### Example Resolved

Mail-Shop uses information codes to represent the list of valid values for the courtesy title. This is illustrated in Figure 4.3.
