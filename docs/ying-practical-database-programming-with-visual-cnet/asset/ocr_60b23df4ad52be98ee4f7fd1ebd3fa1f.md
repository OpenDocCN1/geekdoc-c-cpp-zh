ized, or nongeneric, collection to be queried in the LINQ pattern. They do this by creating a strongly typed collection of objects. The Queryable class defines two similar methods, Cast<TResult>(IQueryable) and OfType<TResult>(IQueryable), which operate on objects of type Queryable.

The standard query operators differ in the timing of their execution, depending on whether they return a singleton value or a sequence of values. Those methods that return a singleton value (e.g., Average and Sum) execute immediately. Methods that return a sequence defer the query execution and return an enumerable object.

In the case of the methods that operate on in-memory collections, that is, those methods that extend IEnumerable<T>, the returned enumerable object captures the arguments that were passed to the method. When that object is enumerated, the logic of the query operator is employed and the query results are returned.

In contrast, methods that extend IEnumerable<T> do not implement any querying behavior but build an expression tree that represents the query to be performed. The query processing is handled by the source IQueryable<T> object.

Calls to query methods can be chained together in one query, which enables queries to become arbitrarily complex. According to its functionality, the Standard Query Operator can be divided into two categories: Deferred Standard Query Operators and Nondeferred Standard Query Operators. Table 4.1 lists some of the most often used Standard Query Operators.

Because of the limitation of the space, we will select some of the most often used SQO methods and give a detailed discussion of them one by one.

# Table 4.1 Most Often Used Standard Query Operators

| Standard Query Operator | Purpose | Deferred |
|---|---|---|
| All | Quantifiers | No |
| Any | Quantifiers | No |
| AsEnumerable | Conversion | Yes |
| Average | Aggregate | No |
| Cast | Conversion | Yes |
| Distinct | Set | Yes |
| ElementAt | Element | No |
| First | Element | No |
| First | Join | Yes |
| Join | Element | No |
| Last | Element | Yes |
| OfType | Conversion | Yes |
| OrderBy | Ordering | Yes |
| Select | Projection | Yes |
| Single | Element | No |
| Sum | Aggregate | No |
| ToArray | Conversion | No |
| ToList | Conversion | No |
| Where | Restriction | Yes |