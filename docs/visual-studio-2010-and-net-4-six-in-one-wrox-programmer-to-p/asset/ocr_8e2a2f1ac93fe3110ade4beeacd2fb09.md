that accepts any LINQ-to-Objects or LINQ-to-XML query and automatically utilizes multiple processors or cores for execution when they are available."

PLINQ is composed of the following:

+   Task Parallel Library (TPL) — This is a task parallelism component.

+   Parallel LINQ (PLINQ) — This is a concurrency execution engine built on top of the managed environment of the CLR.

Following is an example of a typical PLINQ query:

```
var myList = Enumerable.Range(1, 50);
var result = from i in myList.AsParallel() where i <= 10 select i;
foreach (var x in result)
{
    Console.WriteLine(x);
}
```

The AsParallel() extension method is defined as follows:

```
public static class System.Linq.ParallelEnumerable {
    public static IParellelEnumerable<T> AsParallel<T>(
    //this IEnumerable<T> source) {
    //Other Standard Query Operators
}
```

# ENTITY FRAMEWORK

The Entity Framework is an extended ORM from Microsoft that is used to reduce the impedance mismatch between the relational and the object model in an application. It makes this possible through the Entity Data Model (EDM), an extended Entity Relational Model that allows you to work with domain-specific properties, rather than being concerned about how the data is actually represented and stored in the underlying database.

The Entity Framework is called an extended ORM because it provides the following additional features over and above an ORM:

+   Change tracking

+   Entity inheritance

# Entity Framework Architecture

Following are the architectural components of the Entity Framework:

+   The Entity Data Model (EDM)

+   LINQ to Entities

+   Entity Client

+   Object Services

+   Entity SQL