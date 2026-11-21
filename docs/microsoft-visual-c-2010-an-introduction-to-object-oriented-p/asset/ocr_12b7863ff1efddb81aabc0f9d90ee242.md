# Understanding Implicitly Typed Variables

+   1. An implicitly typed variable has a data type that is inferred from the expression used to initialize the variable.

+   2. To create an implicitly typed variable, you use a variable declaration with implicit as the data type.

+   3. When you use an implicitly typed variable, the C# compiler decides on a data type for you.

The false statement is #2. To create an implicitly typed variable, you use a variable declaration with var as this data type.

# Understanding LINQ

As you have studied C#, you have become comfortable with the ideas of objects and classes. However, businesses operate using data that frequently is stored in relational databases. Applications that tried to bridge the gap between modern languages and traditional databases have been difficult to build and maintain. To reduce the complexity of accessing and integrating data that is stored in databases and other collections, Microsoft Corporation developed the LINQ (Language INtegrated Query) Project to provide queries that can be used in C# and Visual Basic.

In older versions of C#, you could access database data by passing an SQL string to a database object (and you still can do so). For example, if you want to select all the fields in records in a table named tb1Students for which the field GradePointAverage is greater than 3.0, you could create a string such as "SELECT * from tb1Students WHERE GradePointAverage > 3.00" and pass it to an object of type OleDbCommand, which is a built-in type used to access databases. (The "Ole" stands for "Object linking and embedding.") You also would be required to type a few other statements that performed tasks like establishing a connection to the database and opening the database, and the select command would then select all the fields for all the records in the table that