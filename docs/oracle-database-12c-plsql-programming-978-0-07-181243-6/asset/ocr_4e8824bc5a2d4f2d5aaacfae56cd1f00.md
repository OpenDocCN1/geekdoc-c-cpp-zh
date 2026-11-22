Collections are arrays and lists—at least, that's the way they've been labeled since the advent of Java. An array is a collection of a fixed number of elements that share the same data type. A list is a collection of any number of elements that share the same data type. A list is generally more flexible than an array because you don't have to know before you create a list how many elements belong in the collection

Oracle Database 12c provides you with a very powerful collection framework, and the framework lets you create collections in a SQL or PL/SQL context. You can use the collection framework to create the equivalent of arrays, sets, bags, hash tables, and unordered tables.

There are four sections in this chapter. The “Introduction to Collections” section explains the Oracle Database 12c collection framework. The “Object Types: Varray and Table Collections” section shows you how to create and work with varrays and table collections. The “Associative Arrays” section shows you how to work with structures that map keys to values. The “Oracle Collection API” section describes and illustrates the application programming interface (API) for Oracle's collection types.

# Introduction to Collections

Oracle 8i Database forward provides three types of collections. Two are SQL collections and one is a PL/SQL-only collection. Oracle implements a SQL array as a varray data type and implements a SQL list as a table data type. The PL/SQL-only collection is an associative array or an index-by table data type and is implemented as a list. While the SQL collections are numerically indexed, you can index an associative array with numbers or strings.

You can implement Oracle SQL collection data types in SQL or PL/SQL. SQL collections are schema-level object types. Although you can implement SQL collection data types in PL/SQL, it's best to implement them in SQL, because any SQL data type can be accessed from SQL or PL/SQL. Associative arrays don't enjoy this interchangeable characteristic, and their use is limited to inside a PL/SQL scope.

Oracle Database 12c does provide the ability to use a PL/SQL composite data type inside an embedded SQL statement. However, you must declare a local variable of the PL/SQL collection type in the local or containing PL/SQL block first. Then, you embed the SQL statement in the local PL/SQL block. There's a complete example in the “PL/SQL-Specific Data Types Allowed in SQL” section of Chapter 2.

> **Oracle PL/SQL Tables**
> 
> The Oracle Database PL/SQL Language Reference 12c Release 1 tells us that associative arrays were previously called PL/SQL tables or index-by tables. Thus, to be consistent with Oracle's official lingo, you should use the term associative array instead. If you frequent Oracle forums, don't be surprised if you still encounter the term PL/SQL table or index-by table being used in discussions.