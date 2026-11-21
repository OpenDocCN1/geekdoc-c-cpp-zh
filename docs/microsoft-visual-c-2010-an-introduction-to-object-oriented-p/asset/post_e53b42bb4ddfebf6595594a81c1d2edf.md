

| SQL Statement | Explanation |
|---|---|
| SELECT itemNumber, price FROM tblInventory | Shows only the item number and price for all five records. |
| SELECT * FROM tblInventory WHERE price > 5.00 | Shows all fields from only those records in which price is greater than $5.00—items 144 and 312. |
| SELECT itemNumber FROM tblInventory WHERE quantityInStock > 200 AND price > 10.00 | Shows item number 144—the only record that has a quantity greater than 200 as well as a price greater than $10.00. |
| SELECT description, price FROM tblInventory WHERE description = "Pkg 20 napkins" OR itemNumber < 200 | Shows the description and price fields for the package of 12 party plates and the package of 20 napkins. Each selected record only needs to satisfy one of the two criteria. |
| SELECT itemNumber FROM tblInventory WHERE NOT price < 14.00 | Shows the item number for the only record in which the price is not less than $14.00—item 144. |

### Figure 15-4 Sample SQL statements and explanations

## Creating SQL Queries

- 1. A query is a question that causes database software to extract appropriate fields and records from a table.
- 2. The most common language that database administrators use to access data in their tables is Structured Query Language, or SQL.
- 3. The basic form of the SQL command that retrieves selected records from a table is RETRIEVE-FROM-SELECTION.

The false statement is #3. The basic form of the SQL command that retrieves selected records from a table is SELECT-FROM-WHERE.

## Creating an Access Database

Microsoft Office Access is a relational database that is part of some versions of the Microsoft Office system. It combines the relational Microsoft Jet Database Engine with a GUI user interface and other tools. Access is not the only database on the market, but it is convenient for many users because it comes packaged with some versions of Microsoft Office. Using Access correctly and efficiently can take some time to learn; at most colleges, you can take at least a two-semester course to learn Access thoroughly. This section introduces you to Access as an example of a typical database.

Access was the name of an earlier failed Microsoft communications program. The corporation reused the name when it developed its database software in 1992.

Figure 15-5 shows the environment in which a database table is designed in Access. Suppose Cartman College wants to keep track of some student data in a database. To keep the example simple, suppose the college wants to store only an ID number, first and last names, and a GPA for each student. In Access, a database developer can type field names for the data that will be stored and can assign an appropriate data type for each. In Figure 15-5, a tblStudents table is defined, including fields for ID, LastName, FirstName, and GradePointAverage.

Other popular database packages include Microsoft SQL, MySQL, Borland Paradox, FileMaker Pro, Lotus Approach, Oracle XE, and Sun StarBase.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_742_0.png)

### Figure 15-5 The Design view of the tblStudents table in Access

Figure 15-5 shows that the ID field type was chosen to be AutoNumber, which means Access will automatically assign consecutive numbers to each new record as it is entered. Figure 15-5 also shows Microsoft Access 2007, which was the latest available version of Access when this book was in production. If you are using a different version, your screen might look slightly different.

After a table's design has been completed, a user can enter data into the table. Figure 15-6 shows the tblStudents table in Access's Datasheet view, in which a user can type data like it would be typed into a spreadsheet. The column headings in the datasheet are provided automatically based on the names that were selected in the Design view.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_743_0.png)

### Figure 15-6 The Datasheet view of the tblStudents table in Access

In a database actually used by a college, many more fields would be stored for each student and additional tables would be created for courses, faculty, and so on. However, this small database provides enough data to demonstrate using C# to access the stored data.

## Creating an Access Database

- 1. Microsoft Office Access is a relational database that is part of the Microsoft Office system.
- 2. Access is the only popular commercial database that can be used with C#.
- 3. In Access, a user designs tables by choosing fields and data types; then the user can enter data into the tables.

## Understanding Implicitly Typed Variables

An **implicitly typed variable** has a data type that is inferred from the expression used to initialize the variable. To create an implicitly typed variable, you use a variable declaration with **var** as the data type. When you use an implicitly typed variable, the C# compiler decides on a data type for you. This process is called **type inference**—an object’s set of allowed properties and methods is not fixed when the code is written, but is determined when the program executes.

> Using var to create implicitly typed variables is also called **duck typing** because it fits the phrase, “If it walks like a duck and quacks like a duck, I would call it a duck.” The phrase is attributed to an American writer and poet, James Whitcomb Riley, who lived from 1849 to 1916.

For example, in the following statement, **money** is implicitly typed as a **double** because the value assigned to the variable is a **double**:

```
var money = 1.99;
```

Because **money** is a **double**, you can, for example, perform arithmetic with it. If the declaration had been **var money = “a dollar ninety-nine”;** then **money** would be a string and you could not perform arithmetic with it. The statement **var money = 1.99;** has exactly the same meaning as the following:

```
double money = 1.99;
```

Other examples of assigning values to implicitly typed variables include the following:

- var age = 30; has the same meaning as int age = 30;
- var name = "Roxy"; has the same meaning as string name = "Roxy";
- var book = new Book() has the same meaning as Book book = new Book();
- var emp = new Employee(101, "Smith", 15.00); has the same meaning as Employee emp = new Employee(101, "Smith", 15.00);

> Although each of these uses of var is a valid C# statement, you should not use var simply to avoid declaring a data type for an item. The var keyword should be used only in specific situations, such as with LINQ statements.

You have already learned that you can use the foreach statement to process array elements. For example, the following code displays each **double** in the **payRate** array:

```
double[] payRate = {6.00, 7.35, 8.12, 12.45, 22.22};
foreach(double money in payRate)
    Console.WriteLine("{0}", money.ToString("C"));
```

In this example, **money** is declared as a **double** and is used as the **iteration variable**—the variable that is used to hold each successive value in the array. Alternatively, you can declare the iteration variable in a foreach statement to be an implicitly typed local variable.

In this case, the iteration variable's type is inferred from the collection type it uses. For example, the same results can be achieved with the following:

```
double[] payRate = { 6.00, 7.35, 8.12, 12.45, 22.22};
foreach(var money in payRate)
Console.WriteLine("{0}", money.ToString("C"));
```

In this example, money is implied to be a double because payRate is an array of doubles. In Figure 15-7, the implicitly typed variable n is an int because numbers is an int array. Figure 15-8 shows the program's output.

```
using System;
public class ImplicitVariableDemo
{
    public static void Main()
    {
        int[] numbers = { 6, 4, 2, 1, 8, 3, 7, 5, 2, 0 };
        Console.WriteLine("Numbers List");
        foreach (var n in numbers)
        Console.WriteLine("{0} ", n);
        Console.WriteLine();
    }
}
```

### Figure 15-7 The ImplicitVariableDemo class

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_745_0.png)

### Figure 15-8 Output of the ImplicitVariableDemo program

Unlike C#, Visual Basic is considered to be a weakly typed language. If you run a VB program in Visual Studio 2008, you have the option of declaring Option Strict, which means that types will be checked.

When you declare a variable, usually you want to assign a data type. One advantage of a modern programming language like C# is that it is strongly typed. When a language is strongly typed, severe restrictions are placed on what data types can be mixed. Strong typing prevents certain errors—for example, the loss of data that might occur if you inadvertently assigned a double to an integer. You will use implicitly typed variables frequently in LINQ statements, which help you access data stored in a database.

