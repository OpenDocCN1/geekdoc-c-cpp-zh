
Given these class definitions, what will the following code display?
Plant p = new Tree();
p.Message();

- 3. Write a property named Temperature in a base class, with get and set accessors, which works in conjunction with a private double field _temperature.

- 4. Write a property named Temperature in a derived class that should override the property named Temperature defined in question 3 in such a way that the get accessor returns the temperature value of the base class increased by 1.2 times.

- 5. Create an abstract class called Star. Include an abstract method named SolarMasses that returns a value of the double data type.

## Programming Problems

VideoNote Solving the Employee and ProductionWorker Classes Problem

- 1. Employee and ProductionWorker Classes

Create an Employee class that has properties for the following data:

- Employee name
- Employee number

Next, create a class named ProductionWorker that is derived from the Employee class. The ProductionWorker class should have properties to hold the following data:

- Shift number (an integer, such as 1, 2, or 3)
- Hourly pay rate

The workday is divided into two shifts: day and night. The Shift property will hold an integer value representing the shift that the employee works. The day shift is shift 1 and the night shift is shift 2.

Create an application that creates an object of the ProductionWorker class and lets the user enter data for each of the object’s properties. Retrieve the object’s properties and display their values.

- 2. ShiftSupervisor Class

In a particular factory, a shift supervisor is a salaried employee who supervises a shift. In addition to a salary, the shift supervisor earns a yearly bonus when his or her shift meets production goals. Create a ShiftSupervisor class that is derived from the Employee class you created in Programming Problem 1. The ShiftSupervisor class should have a property that holds the annual salary and a property that holds the annual production bonus that a shift supervisor has earned. Demonstrate the class in an application.

- 3. TeamLeader Class

In a particular factory, a team leader is an hourly paid ProductionWorker that leads a small team. In addition to hourly pay, team leaders earn a fixed monthly bonus. Team leaders are required to attend a minimum number of hours of training per year. Design a TeamLeader class that is derived from the ProductionWorker class you created in Programming Problem 1. The TeamLeader class should have properties for the monthly bonus amount, the required number of training hours, and the number of training hours that the team leader has attended. Demonstrate the class in an application.

- 4. Person and Customer Classes

Design a class named Person with properties for holding a person’s name, address, and telephone number. Next, design a class named Customer, which is derived from the Person class. The Customer class should have a property for a customer number and a Boolean property indicating whether the customer wishes to be on a mailing list. Demonstrate an object of the Customer class in a simple application.

- 5. PreferredCustomer Class

A retail store has a preferred customer plan where customers can earn discounts on all their purchases. The amount of a customer's discount is determined by the amount of the customer's cumulative purchases as follows:

- When a preferred customer spends $500, he or she gets a 5 percent discount on all future purchases.
- When a preferred customer spends $1,000, he or she gets a 6 percent discount on all future purchases.
- When a preferred customer spends $1,500, he or she gets a 7 percent discount on all future purchases.
- When a preferred customer spends $2,000 or more, he or she gets a 10 percent discount on all future purchases.

Design a class named PreferredCustomer, which is derived from the Customer class you created in Programming Problem 4. The PreferredCustomer class should have properties for the amount of the customer's purchases and the customer's discount level. Demonstrate the class in a simple application.

## CHAPTER 11 Databases

- 11.1 Introduction to Database Management Systems
- 11.2 Tables, Rows, and Columns
- 11.3 Creating a Database in Visual Studio
- 11.4 The DataGridView Control
- 11.5 Connecting to an Existing Database and Using Details View Controls
- 11.6 More About Data-Bound Controls
- 11.7 Selecting Data with the SQL Select Statement

### 11.1 Introduction to Database Management Systems

> CONCEPT: A database management system (DBMS) is software that manages large collections of data.

If an application needs to store only a small amount of data, traditional files work well. These types of files are not practical, however, when a large amount of data must be stored and manipulated. Many businesses keep hundreds of thousands—or even millions—of data items in files. When a traditional file contains this much data, simple operations such as searching, inserting, and deleting become cumbersome and inefficient.

When developing applications that work with an intensive amount of data, most developers prefer to use a database management system. A database management system (DBMS) is software that is specifically designed to store, retrieve, and manipulate large amounts of data in an organized and efficient manner. Once the data is stored using the database management system, applications may be written in C# or other languages to communicate with the DBMS. Rather than retrieving or manipulating the data directly, applications can send instructions to the DBMS. The DBMS carries out those instructions and sends the results back to the application, as Figure 11-1 illustrates.

Although Figure 11-1 is simplified, it illustrates the layered nature of an application that works with a DBMS. The topmost layer of software, which—in this case—is written in C#, interacts with the user. It also sends instructions to the next layer of software, the DBMS. The DBMS works directly with the data and sends the results of operations back to the application.

Figure 11-1 A C# application interacting with a DBMS, which manipulates data

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_666_0.png)

Suppose a company keeps all its product records in a database. The company has a C# application that allows the user to look up information on any product by entering its product ID number. The C# application instructs the DBMS to retrieve the record for the product with the specified product ID number. The DBMS retrieves the product record and sends the data back to the C# application. The C# application displays the data to the user.

The advantage of this layered approach to software development is that the C# programmer does not need to know about the physical structure of the data. He or she needs to know only how to interact with the DBMS. The DBMS handles the actual reading of, writing of, and searching for data.

### SQL Server Express Edition

There are numerous DBMSs in use today, and Visual C# can interact with many of them. Some of the more popular ones are Microsoft SQL Server, Oracle, DB2, MySQL, and Microsoft Access. In this book, we use Microsoft SQL Server Express Edition because it is automatically installed on your system when you install Visual Studio.

### Checkpoint

- 11.1 What is a database management system (DBMS)?
- 11.2 Why do most businesses use a DBMS to store their data instead of creating their own text files to hold the data?
- 11.3 When developing a C# application that uses a DBMS to store and manipulate data, why doesn't the programmer need to know specific details about the physical structure of the data?

### 11.2 Tables, Rows, and Columns

CONCEPT: Data that is stored in a database is organized into tables, rows, and columns.

A database management system stores data in a database. The data that is stored in a database is organized into one or more tables. Each table holds a collection of related data. The data that is stored in a table is then organized into rows and columns. A row is a complete set of information about a single item. The data that is stored in a row is divided into columns. Each column holds an individual piece of information about the item.

For example, suppose we are developing a phone book application and we want to store a list of names and phone numbers in a database. We initially store the following list:

- Katie Allen 555-1234
- Jill Ammons 555-5678
- Kevin Brown 555-9012
- Elisa Garcia 555-3456
- Jeff Jenkins 555-7890
- Leo Killian 555-1122
- Marcia Potemkin 555-3344
- Kelsey Rose 555-5566

Think about how this data would appear if we stored it as rows and columns in a spreadsheet. We would put the names in one column and the phone numbers in another column. Each row, then, would contain data about one person. Figure 11-2 shows how the third row contains the name and phone number for Kevin Brown.

Figure 11-2 The table

| Name | Phone |
|---|---|
| Katie Allen | 555-1234 |
| Jill Ammons | 555-5678 |
| Kevin Brown | 555-9012 |
| Elisa Garcia | 555-3456 |
| Jeff Jenkins | 555-7890 |
| Leo Killian | 555-1122 |
| Marcia Potemkin | 555-3344 |
| Kelsey Rose | 555-5566 |

This row contains data about one person: Name: Kevin Brown Phone: 555-9012

When we create a database table to hold this information, we organize it in a similar manner. We give the table a name, such as Person. In the table, we create a column for the names and a column for the phone numbers. Each column in a table must have a name, so we can name our columns Name and Phone, respectively.

### Column Data Types

When you create a database table, you must specify a data type for the columns. The data types that you can choose from are not C# data types, however. They are the data types that are provided by the DBMS. In this book, we are using Microsoft SQL Server,
