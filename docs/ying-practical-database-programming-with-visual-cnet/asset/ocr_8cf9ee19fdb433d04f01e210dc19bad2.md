with traditional string functions and regular expressions. For example, you can use the Split or Split() method to create an array of strings that you can then query or modify by using LINQ. You can use the IsMatch() method in the where clause of a LINQ query. And you can use LINQ to query or modify the MatchCollection results returned by a regular expression.

You can query, analyze, and modify text blocks by splitting them into a queryable array of smaller strings by using the Split() method. You can split the source text into words, sentences, paragraphs, pages, or any other criteria and then perform additional splits if they are required in your query. Many different types of text files consist of a series of lines, often with similar formatting, such as tab- or comma-delimited files or fixed-length lines. After you read such a text file into memory, you can use LINQ to query and/or modify the lines. LINQ queries also simplify the task of combining data from multiple sources.

Two example projects are provided in this part to illustrate (1) how to query a string to determine the number of numeric digits it contains, and (2) how to sort lines of structured text, such as comma-separated values, by any field in the line.

# 4.4.2.1 Query a String to Determine Number of Numeric Digits

Because the String class implements the generic IEnumerable<T> interface, any string can be queried as a sequence of characters. However, this is not a common use of LINQ. For complex pattern-matching operations, use the Regex class.

The following example queries a string to determine the number of numeric digits it contains. Note that the query is “reused” after it is executed the first time. This is possible because the query itself does not store any actual results.

Create a new C# Console project and name it as QueryStringLINQ, and enter the codes shown in Figure 4.24 into the code window of this new project.

Let’s take a closer look at this piece of code to see how it works.

+   A. The namespace System.IO is added into the namespace declaration section of this project since we need to use some components defined in that namespace.
+   
+   B. A string object or a generic collection aString is created, and this will work as a data source to be queried by LINQ to Objects.
+   
+   C. The LINQ to Objects query is created and initialized with three clauses. The method IsDigit() is used as the filtering condition for the where clause and ch is the range variable. All digital elements in this string collection will be filtered, selected, and returned. A Cast() operator is used for the returned query collection with an IEnumerable<T> interface, and T is replaced by the real data type char here.
+   
+   D. The query is executed by using a foreach loop and c is an iteration variable. The queried digits are displayed by using the Console.WriteLine() method.
+   
+   E. The Count() method is executed to query the number of digits existing in the queried string. This query is “reused” because the query itself does not store any actual results.
+   
+   F. Another query, or the second query, is created and initialized. The purpose of this query is to retrieve all letters before the first dash line in the string collection.
+   
+   G. The second query is executed and the result is displayed using the Console.WriteLine() method.