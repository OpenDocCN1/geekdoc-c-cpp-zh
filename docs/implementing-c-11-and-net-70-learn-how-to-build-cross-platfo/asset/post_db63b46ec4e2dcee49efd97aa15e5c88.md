
with associated salaries. Also, there is a finite number of factories where the employee work. But what happens if one of the job titles gets the salary associated with it increased? Or what if a particular factory gets closed and its employees need to be transferred to a nearby factory? If you have the job title, salary, and site data stored on the same table as the employee information, you will then need to find and update every record that has outdated information. If you have a large organization with thousands of employees, then this process might take longer.

- Also, a single flat table makes it difficult to store employee shift information. We currently have shift start and end time. This is OK if a given employee is always doing the same shift and if the factory is open only on specific days. But what if this is not the case? What if the factory is open 24/7, and each employee may be doing a combination of different shifts? Or what if the same employee shifts in different factories? This would be very difficult to store in a flat table. You would either need to store this information in a free text field, which will be harder to query or you would need multiple redundant columns for multiple start and end times and days worked.

These are, perhaps, the most obvious disadvantage of storing a large amount of data inside a flat table. But a relational database will be able to address all these issues. All we need to do is turn this flat table into multiple tables linked to each other. And this is what we will do next.

## Introducing primary keys

Before splitting our table, we will first add a primary key to it. The primary key is a column that has a unique value in each row. Or it can be a mixture of multiple columns, but the combination of the values in each row still must be unique.

Using a primary key has multiple advantages. But the main ones are as follows:

- A primary key acts as both a unique identifier of a record and its index, so a specific record becomes faster to retrieve.

- A primary key of one table can be used as the so-called foreign key in another table, enabling a relationship between two tables.

So, what could we use as a primary key in our table? Well, theoretically, we could use a combination of the first and the last name. But then, there is no guarantee that we will have a unique combination in every row, as unlucky people who share the same name exist. Perhaps we could add a date of birth to it. Even then, it would not necessarily guarantee uniqueness. Also, having different data types in our primary key will make it more complicated and harder to manage.

To address this, we will just do what is commonly done in this situation and add another column that will just store the primary key. It will be an integer column with auto-generated sequential values, so each record is guaranteed to have a unique value. This type of column is usually referred to as identity. Its name could either be id or table name_id, such as employee_id. Next, we will apply the technique known as normalization to split the table into multiple tables.

## Normalization and foreign key relationships

Normalization is the process of removing repeated and redundant data from one table and moving it into separate tables, which the original table will still be able to refer to. This way, instead of being repeated, each value will be stored in its own table. Then, if another table needs to refer to this value, it will refer to the index of the record of the table where this value is stored. So, if you then need to change the value (such as the name of the factory or a job title), you will only have to change it in a single place.

Now, we will apply normalization to our own data. Since we have a finite number of job types, each having its own annual salary, we will move job information into a separate table, which will have a structure outlined in table 5.2:

| Column name | Data type | Notes |
|---|---|---|
| Job ID | Integer (identity) | Primary key |
| Job Title | Textual | |
| Compensation | Decimal | |

Table 5.2: The structure of the jobs table

Next, we can create a table containing information on factories, as outlined in table 5.3:

| Column name | Data type | Notes |
|---|---|---|
| Factory ID | Integer (identity) | Primary key |
| Factory Name | Textual | |
| Factory Location | Textual | |

Table 5.3: The structure of Factories table

We will take care of the shift table later. For now, we will get back to our tables containing the remaining employee data, which will now be structured as shown in table 5.4:

| Column name | Data type | Notes |
|---|---|---|
| Employee ID | Integer (identity) | Primary key |
| First Name | Textual | |
| Last Name | Textual | |
| Date of Birth | Date | |
| Date of joining the Company | Date | |
| Job ID | Integer | Foreign key (matches a primary key of Jobs table) |

Here, we have our first example of a relationship between two tables via a foreign key. Job ID column in the **Employees** table refers to the **Job ID** column in the **Jobs** table. Here, we have a one-to-many relationship between a job and employees, as there can be multiple employees with the same job title. In the preceding example (and in any other instance of foreign key relationships), the value that you put into the **Job ID** column of the **Employees** table must match a value that exists in the **Job ID** column of the **Jobs** table.

Finally, we will add a **Shifts** table, which will be structured as shown in table 5.5:

| Column name | Data type | Notes |
|---|---|---|
| Shift Id | Integer (identity) | Primary key |
| Weekday | Integer | Must be between 1 and 7 |
| Start Time | Time | |
| End Time | Time | |
| Employee ID | Integer | Foreign key (primary key of Employees table) |
| Factory ID | Integer | Foreign key (primary key of Factories table) |

Now, we can easily store detailed enough information about the shifts employees are assigned to do. Now, it is also possible to associate an employee with multiple factories via the Shifts table. So, there is now a many-to-many relationship between employees and factories.

This concludes an overview of relational databases. Of course, the subject is much larger, especially as every type of RDBMS has its own nuances. But we have covered enough of the basics to be able to understand how EF7 works. So, let us set our environment up for using it.

## Introducing entity framework 7

So far, we have briefly mentioned that relational databases rely on the language called SQL for data retrieval and manipulation. But if you are using an ORM, such as entity framework 7 (EF7), you would not have to use SQL directly in most cases. Your tables and relationships will be represented by objects in the code, which, in C#, would normally be either classes or records. The ORM will do all the necessary mapping for you.

To start working with EF7, you will need two things: EF CLI tools and a NuGet package representing a specific RDBMS provider.

EF7 supports the following providers:

- Microsoft SQL Server: Represented by `Microsoft.EntityFrameworkCore.SqlServer` NuGet package.
- SQLite: Represented by `Microsoft.EntityFrameworkCore.Sqlite` NuGet package.
- Azure Cosmos DB: Represented by `Microsoft.EntityFrameworkCore.Cosmos` NuGet package.
- PostgreSQL: Represented by `Npgsql.EntityFrameworkCore.PostgreSQL` NuGet package.
- MySQL: Represented by `Pomelo.EntityFrameworkCore.MySql` NuGet package.
- In-memory database: Represented `Microsoft.EntityFrameworkCore.InMemory` NuGet package.

Not all these providers represent true relational databases. For example, Azure Cosmos DB is a document store, a different type of database. Likewise, In-memory Database is not a real database. But nevertheless, a relational database is the primary database type, EF7, designed to work with.

To install EF CLI tools, you can execute the following command in your terminal:

```
dotnet tool install --global dotnet-ef
```

If you already have the tools installed, you can execute the following command to update them to the latest version:

```
dotnet tool update --global dotnet-ef
```

You can use EF7 on any OS that can work with .NET. But Visual Studio 2022 for Windows has the richest user experience. For example, Visual Studio 2022 comes with an inbuilt version of SQL Server called LocalDB, so you do not have to set up an instance of SQL Server manually. It just needs to be enabled via Visual Studio
