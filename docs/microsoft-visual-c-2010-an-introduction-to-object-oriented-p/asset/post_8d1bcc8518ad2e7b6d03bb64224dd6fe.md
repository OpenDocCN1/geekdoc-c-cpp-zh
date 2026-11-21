
## Understanding Implicitly Typed Variables

- 1. An implicitly typed variable has a data type that is inferred from the expression used to initialize the variable.
- 2. To create an implicitly typed variable, you use a variable declaration with implicit as the data type.
- 3. When you use an implicitly typed variable, the C# compiler decides on a data type for you.

The false statement is #2. To create an implicitly typed variable, you use a variable declaration with var as this data type.

## Understanding LINQ

As you have studied C#, you have become comfortable with the ideas of objects and classes. However, businesses operate using data that frequently is stored in relational databases. Applications that tried to bridge the gap between modern languages and traditional databases have been difficult to build and maintain. To reduce the complexity of accessing and integrating data that is stored in databases and other collections, Microsoft Corporation developed the LINQ (Language INtegrated Query) Project to provide queries that can be used in C# and Visual Basic.

In older versions of C#, you could access database data by passing an SQL string to a database object (and you still can do so). For example, if you want to select all the fields in records in a table named tblStudents for which the field GradePointAverage is greater than 3.0, you could create a string such as "SELECT * from tblStudents WHERE GradePointAverage > 3.00" and pass it to an object of type OleDbCommand, which is a built-in type used to access databases. (The "Ole" stands for "Object linking and embedding.") You also would be required to type a few other statements that performed tasks like establishing a connection to the database and opening the database, and the select command would then select all the fields for all the records in the table that met the GPA criterion. The drawback to using a string command is that C# does not provide any syntax checking for characters stored within a string. For example, if you misspelled SELECT or GradePointAverage, the compiler would not issue an error message, but the program would fail when you executed it. Obviously, allowing any spelling is a beneficial feature when you want to store people's names or addresses, but it is a shortcoming when you want to issue a correct command.

LINQ was created to help solve these problems. LINQ provides a set of general-purpose standard operators that allow queries to be constructed using syntax that is easy to understand. This syntax is similar to SQLs, and the compiler can check it for errors. The operators defined in LINQ can be used to query arrays, enumerable classes, XML, relational databases, and other sources. This chapter concentrates on arrays and databases, but the LINQ queries you learn can be used with many types of data.

> The operator where is a restriction operator, or one that places a restriction on which data is added to a collection. The operator select is a projection operator, or one that projects, or sends off, specific data from a collection.

Some keywords in the LINQ vocabulary include the following:

- select indicates what to select.
- from indicates the collection or sequence from which data will be drawn.
- where indicates conditions for selecting records.

It is no accident that these are the same words you learned about in the discussion of SQL earlier in this chapter.

Figure 15-9 shows an example of LINQ in action. In the first shaded section, an implicitly typed collection, highNums, is constructed from each variable x in the numbers array where the value of x is greater than 3. The foreach loop uses the sequence that is a subset of the original array to display all the records that meet the selection criteria—that is, all the integers greater than 3. Figure 15-10 shows the output.

```
using System;
using System.Linq;
public class LinqDemo1
{
    public static void Main()
    {
        int[] numbers = { 6, 4, 2, 1, 8, 3, 7, 5, 2, 0 };
        const int CUTOFF = 3;
        var highNums =
            from x in numbers
            where x > CUTOFF
            select x;
        Console.WriteLine("Numbers > " + CUTOFF);
        foreach (var n in highNums)
        {
            Console.Write("{0} ", n);
        }
        Console.WriteLine();
    }
}
```

### Figure 15-9 LinqDemo1 program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_748_0.png)

### Figure 15-10 Output of the LinqDemo1 application

You can use LINQ with more complicated sequences, such as an array of objects. Figure 15-11 shows a Student class that is similar to many you have seen throughout this book. The class contains three auto-implemented properties and a constructor that requires three parameters. Figure 15-12 provides an example of how LINQ can select specific Students from an array. Figure 15-13 shows this output.

```
class Student
{
    public Student(int num, string name, double avg)
    {
        IdNumber = num;
        Name = name;
        GradePointAverage = avg;
    }
    public int IdNumber {get; set;}
    public string Name {get; set;}
    public double GradePointAverage {get; set;}
}
```

### Figure 15-11 Student class

```
using System;
using System.Linq;
public class LinqDemo2
{
    public static void Main()
    {
        Student[] stus = { new Student(1, "Jones", 3.1),
                           new Student(2, "Kimball", 2.9),
                           new Student(5, "Oliver", 2.6),
                           new Student(6, "Mitchell", 3.0),
                           new Student(8, "Lee", 4.0),
                           new Student(10, "Cooper", 3.5) };
        const double CUTOFF = 3.0;
        var goodStudents =
            from s in stus
            where s.GradePointAverage > CUTOFF
            select s;
        Console.WriteLine("Students with GPA > " + CUTOFF);
        foreach (var s in goodStudents)
        {
            Console.WriteLine("{0,3} {1,-8} {2,5}", s.IdNumber,
                s.Name, s.GradePointAverage.ToString("F1"));
        }
    }
}
```

### Figure 15-12 LinqDemo2 program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_750_0.png)

### Figure 15-13 Output of the LinqDemo2 program

Although LINQ statements work well to select specific records from an array, you could have used traditional C# statements to achieve the same results. However, few businesses can operate with all their data hard coded and stored in arrays within programs. The true power of LINQ becomes available when you can access an external database.

Watch the video An Introduction to LINQ.

### Understanding LINQ

- 1. An important new feature in the latest version of C# is the ability to access databases.
- 2. LINQ provides a way to query collections such as arrays, enumerable classes, XML, and relational databases.
- 3. Some keywords in the LINQ vocabulary include select, from, and where.

The false statement is #1. In older versions of C#, you could access database data by passing an SQL string to a database object (and you still can do so in current versions of C#).

## Retrieving Data from an Access Database in C#

As with many features of C#, you can write code to access a database table by hand, but you save time and reduce the chance for error by using the built-in tools of the Visual Studio IDE.

Adding a database to a Windows Forms project requires making only a few menu selections and browsing for a stored database. (In the “You Do It” section later in this chapter, you can walk through instructions that add a database to your project.) To add a database table to a Windows Forms project, you can perform two sets of tasks:

- You drag a **DataGridView** object from the IDE's Toolbox onto a Form. As **Figure 15-14** shows, a dialog box appears from which you can select a project data source. (If you inadvertently dismiss the **DataGridView Tasks** dialog box before selecting a data source, you can select **Data Source** from the **Properties** list and make the same selections.)

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_751_0.png)

### Figure 15-14 Selecting a data source for a project

- You make a few choices and browse for the database file to add to the project. After a few more choices, the empty grid appears (see Figure 15-15). The Solution Explorer window at the right side of the screen shows that the CartmanCollegeDatabase has been added to the project. Also note at the bottom of the screen that three objects have been created:

- **cartmanCollegeDataSet**—A **dataset** is a temporary set of data stored in your project. In other words, changes made to this dataset in the program will not automatically alter the original database:

- **tblStudentsBindingSource**—A **BindingSource** object establishes a link from a database to your program.

- **tblStudentsTableAdapter**—A **table adapter** passes data back and forth between the dataset and the BindingSource.
