+   9.1 Introduction
+   9.2 Querying an Array of int Values Using LINQ
+   9.2.1 The from Clause
+   9.2.2 The where Clause
+   9.2.3 The select Clause
+   9.2.4 Iterating Through the Results of the LINQ Query
+   9.2.5 Ordering By Clause
+   9.2.6 Interface IEnumerable<T>
+   9.3 Querying an Array of Employee Objects Using LINQ
+   9.3.1 Accessing the Properties of a LINQ Query's Range Variable
+   9.3.2 Sorting a LINQ Query's Results by Multiple Properties
+   9.3.3 Any, First and Count Extension Methods
+   934 Selecting a Property of an Object
+   935 Creating New Types in the select Clause of a LINQ Query
+   9.4 Introduction to Collections
+   9.4.1 List<T> Collection
+   9.4.2 Dynamically Resizing a List<T> Collection
+   9.5 Querying the Generic List Collection Using LINQ
+   9.5.1 The Tester Class
+   9.5.2 Deferred Execution
+   9.5.3 Extension Methods ToArray and ToList
+   9.5.4 Collection Initializers
+   9.6 Wrap-Up
+   9.7 Deitel LINQ Resource Center
+   Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

# 9.1 Introduction

Chapter 8 introduced arrays—simple data structures used to store items of a specific type. Although commonly used, arrays have limited capabilities. For instance, you must specify an array's size when you create it. If, at execution time, you wish to modify that size, you must do so manually by creating a new array and copying elements into it or by using class Array's Resize method, which performs those tasks for you.

In this chapter, we introduce the .NET Framework's List collection class—which offers greater capabilities than traditional arrays. A List is similar to an array but provides additional functionality, such as dynamic resizing—A list can increase its size when items are added to it. We use the List collection to implement several data manipulations similar to those in the preceding chapter. List and the .NET Framework's other collections are reusable, reliable, powerful and efficient and have been carefully designed and tested to ensure correctness and good performance.

Large amounts of data that need to persist beyond an app's execution are typically stored in a database—an organized collection of data (discussed in Chapter 22). A database management system (DBMS) provides mechanisms for storing, organizing, retrieving and modifying data in a database. A language called SQL (Structured Query Language)—pronounced "sequel"—is the international standard used to perform queries (i.e., to request information that satisfies given criteria) and to manipulate data in relational databases. These organize data in tables that maintain relationships between pieces of data stored in each table—a key goal is to eliminate duplicate data. For years, programs accessing a relational database passed SQL queries to the database management system, then processed the returned results. This chapter introduces C#'s LINQ (Language Integrated Query) capabilities. LINQ allows you to write query expressions, similar to SQL queries, that retrieve information from a variety of data sources, not just databases. In this chapter, we use LINQ to Objects to manipulate objects in memory, such as arrays and Lists.