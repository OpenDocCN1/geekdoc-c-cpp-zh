| Namespace | Purpose |
|---|---|
| System.Linq | Classes and interfaces that support LINQ queries are located at this namespace. |
| System.Collections.Generic | All components related to IEnumerable and IEnumeratable<T> are located at this namespace (LINQ to Objects). |
| System.Data.Linq | All classes and interfaces related to LINQ to SQL are defined in this namespace. |
| System.XML.Linq | All classes and interfaces related to LINQ to XML are defined in this namespace. |
| System.Data.Linq.Mapping | Map a class as an entity class associated with a physical database. |

![](bbox=[0.19, 0.37, 0.71, 0.56])

A typical LINQ architecture is shown in Figure 4.20. Now let's give a brief introduction for each component in LINQ.

# 4.3.1 Overview of LINQ to Objects

The LINQ to Objects component refers to the use of LINQ queries with any IEnumerable or IEnumeratable<T> collection directly, without the use of an intermediate LINQ provider or API such as LINQ to SQL or LINQ to XML. The actual LINQ queries are performed by using the SQO methods that are static methods of the static System.Linq.Enumerable class that you use to create LINQ to Objects queries. You can use LINQ to query any enumerable collections such as List<T>, Array, or Dictionary<TKey, TValue>. The collection may be user defined or may be returned by a .NET Framework API.

In a basic sense, LINQ to Objects represents a new approach to collections, which includes arrays and in-memory data collections. The old way, you had to write complex foreach loops that specified how to retrieve data from a collection. In the LINQ approach, you write declarative code that describes what you want to retrieve.