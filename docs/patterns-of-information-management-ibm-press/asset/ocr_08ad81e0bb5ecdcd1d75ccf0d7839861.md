This mechanism is configured with details of where the information collections are located, how to access them, and the transformations and mappings required to stitch together the information from the different sources in response to the calls to the virtualized information service.

# Consequences

# Benefits:

+   - This pattern avoids creating another copy of the information required to provision the information process.

# Liabilities:

+   - This pattern creates operational dependencies between the information node where the virtual collection is logically hosted and the information nodes whose information services are called to satisfy requests to the virtual collection.

+   - This pattern assumes that the semantics and the level of quality of the information collections it federating are equivalent and the effort to match information across them is suitable for real-time invocation.

# Example Resolved

The stock management system in each of the warehouses supports an information service that can return the stock levels and estimated time to deliver an order. The Shipping application has an information service that calls each of the stock management systems and returns the aggregated stock levels, best delivery time, and warehouse to use.

# Known Uses

There are three basic types of technology used to provide a virtualized information collection illustrated in Figure 5.16. They are sometimes called information federation technologies.

Database-level federation (1) is typically implemented in a database server and provides an SQL interface to a set of virtual tables. When an SQL request is made, the request is broken up and pushed down to the databases that are actually storing the information.

Service-level federation (2) triggers an information process to call the services of the information collections that are storing the information and then collate the results to pass back to the caller.

Both database-level federation and service-level federation are well-established techniques for creating a virtual information collection. There is a third approach that is being explored by a number of organizations that is called semantic federation (3). The SEMANTIC INTEGRATION solution pattern describes this approach in more detail.