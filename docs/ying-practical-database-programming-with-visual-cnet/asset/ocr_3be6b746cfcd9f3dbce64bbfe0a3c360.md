# 4.7.3 ObjectQuery Component

The ObjectQuery generic class represents a query that returns a collection of zero or more typed entities. An object query always belongs to an existing object context. This context provides the connection and metadata information required to compose and execute the query.

# 4.7.4 LINQ to Entities Flow of Execution

Queries against the Entity Framework are represented by command tree queries, which execute against the object context. LINQ to Entities converts LINQ queries to command tree queries, executes the queries against the Entity Framework, and returns objects that can be used by both the Entity Framework and LINQ. The following is the process for creating and executing a LINQ to Entities query:

+   1. Construct an ObjectQuery instance from ObjectContext.
+   2. Compose a LINQ to Entities query in C# by using the ObjectQuery instance.
+   3. LINQ Standard Query Operators and expressions in query are converted to command trees.
+   4. The query, in command tree representation, is executed against the data store. Any exceptions thrown on the data store during execution are passed directly up to the client.
+   5. Query results are materialized back to the client.

Let's take a little detailed discussion for each of these steps.

# Construct an ObjectQuery Instance

The ObjectQuery generic class represents a query that returns a collection of zero or more typed entities. An object query is typically constructed from an existing object context, instead of being manually constructed, and always belongs to that object context. This context provides the connection and metadata information that is required to compose and execute the query. The ObjectQuery generic class implements the IQueryable generic interface, whose builder methods enable LINQ queries to be incrementally built.

# Compose a LINQ to Entities Query

Instances of the ObjectQuery generic class, which implements the generic IQueryable interface, serve as the data source for LINQ to Entities queries. In a query, you specify exactly the information that you want to retrieve from the data source. A query can also specify how that information should be sorted, grouped, and shaped before it is returned. In LINQ, a query is stored in a variable. This query variable takes no action and returns no data; it only stores the query information. After you create a query you must execute that query to retrieve any data.

LINQ to Entities queries can be composed in two different syntaxes: query expression syntax and method-based query syntax. We have provided a very detailed discussion about the query expression syntax and the method-based query syntax with real example codes in Sections 4.5.1.1 and 4.5.1.2. Refer to those sections to get a clear picture for these two syntaxes.