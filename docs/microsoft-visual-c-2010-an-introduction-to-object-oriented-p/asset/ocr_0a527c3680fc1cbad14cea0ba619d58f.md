A query body must end with a select clause or a group clause. Therefore, if you combine orderby and group, orderby must come first and group must come last. For example, to view the students in each GPA category in alphabetical order by last name, you would write the following:

```
var stus = from s in cartmanCollegeDataSet.tblStudents
orderby s.LastName
group s by (int)s.GradePointAverage;
```

Many more LINQ operations are available than can be covered in this chapter. More than 50 operators are available, and they can be combined in practically an infinite number of ways. For example, you can insert and delete records from a database. Additionally, a key feature of normalized relational databases is the ability to make relationships between tables. LINQ allows you to join multiple object collections together using a relatively simple syntax that is familiar to those who already know SQL. As you learn more about databases, C#, and LINQ, you will discover many possibilities and learn to create useful applications that access data and provide business clients with powerful ways to view and use their information.

For more good ideas on working with LINQ, see "101 LINQ Samples" at http://msdn.microsoft.com/en-us/vcsharp/aa336746.aspx.

Watch the video Using LINQ with a Database.

# Using LINQ Operators to Sort and Group Data

Consider the following code:

```
var emps =
from e in this.abcDataSet.tblEmployees
orderby e.LastName
group e by e.Department;
```

+   1. In the collection emps, Brown in Department 1 would come before Adams in Department 3.
+   2. In the collection emps, Graham in Department 4 would come before Lee in Department 7.
+   3. In the collection emps, Kimball in Department 5 would come before Thompson in Department 3.

The false statement is #3. Each lower-numbered department group would precede any higher-numbered group. Within the groups, the employees would be in alphabetical order.