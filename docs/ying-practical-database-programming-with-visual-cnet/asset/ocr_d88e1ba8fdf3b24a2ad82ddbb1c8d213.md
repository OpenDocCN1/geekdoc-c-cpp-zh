```
IQueryable<string> FacultyInfo = from fi in Faculties
where fi.faculty_id == "878880"
select fi.faculty_name;
```

Figure 4.49 Example of expression used in LINQ to Entities.

# Convert the Query to Command Trees

To execute a LINQ to Entities query against the Entity Framework, the LINQ query must be converted to a command tree representation that can be executed against the Entity Framework.

LINQ to Entities queries are comprised of LINQ Standard Query Operators (such as Select, Where, and OrderBy) and expressions. LINQ Standard Query Operators are not defined by a class but rather are static methods in a class. In LINQ, expressions can contain anything allowed by types within the System.Expressions namespace and, by extension, anything that can be represented in a lambda function. This is a superset of the expressions that are allowed by the Entity Framework, which are by definition restricted to operations allowed on the database and supported by ObjectQuery.

In the Entity Framework, both operators and expressions are represented by a single type of hierarchy, which are then placed in a command tree. The command tree is used by the Entity Framework to execute the query. If the LINQ query cannot be expressed as a command tree, an exception will be thrown when the query is being converted. The conversion of LINQ to Entities queries involves two subconversions: the conversion of the Standard Query Operators and the conversion of the expressions. In general, expressions in LINQ to Entities are evaluated on the server, so the behavior of the expression should not be expected to follow CLR semantics. An example of an expression used in LINQ to Entities is shown in Figure 4.49.

# Execute the Query

After the LINQ query is created by the user, it is converted to a representation that is compatible with the Entity Framework (in the form of command trees), which is then executed against the store. At query execution time, all query expressions (or components of the query) are evaluated on the client or on the server. This includes expressions that are used in result materialization or entity projections.

A query expression can be executed in two ways. LINQ queries are executed each time the query variable is iterated, not when the query variable is created; this is referred to as deferred execution. The query can also be forced to execute immediately, which is useful for caching query results. The example shown in Figure 4.50 uses select to return all the rows from Faculty and displays the faculty names. Iterating over the query variable in the foreach loop causes the query to execute.

When a LINQ to Entities query is executed, some expressions in the query might be executed on the server and some parts might be executed locally on the client. Client-side evaluation of an expression takes place before the query is executed on the server. If an expression is evaluated on the client, the result of that evaluation is substituted for the expression in the query, and the query is then executed on the server. Because queries are executed on the data store, the data store configuration overrides the behavior specified in the client. Null value handling and numerical precision are examples of this. Any exceptions thrown during query execution on the server are passed directly up to the client.