| SQL Statement | Description |
|---|---|
| **Data Manipulation** | |
| select | Retrieves data from one or more tables. This statement is the one you use most often. |
| insert | Inserts one or more rows into a table. |
| delete | Deletes one or more rows from a table. |
| update | Updates existing rows in a table. |
| **Data Definition** | |
| create | Creates tables and other database objects. |
| alter | Changes the definitions of a table or other database object. |
| drop | Deletes a table or other database object. |
| use | In scripts, indicates what database subsequent statements apply to. |

![](bbox=[0.12, 0.48, 0.2, 0.56])

Unlike Java statements, statements in SQL aren't case-sensitive, which means that you can write select, Select, or SELECT. You can even write sElEcT for kicks, if you want.

# Creating a SQL Database

Before you can store data in a relational database, you must create the database. Normally you don't do that from a Java program. Instead, you do it by writing a script file that contains the Create statements necessary to create the table and then running the script through the database server's administration program. (Some database servers also let you define databases interactively, but the script approach is preferred because you often need to delete and re-create a database while testing your applications.)

![](bbox=[0.13, 0.75, 0.2, 0.83])

The scripts shown in this section (and in the rest of this chapter) are for version 5.5 of MySQL. MySQL is a free SQL database server that you can download from dev.mysql.com/downloads/mysql/. The complete MySQL download includes both the server and a handy program called the MySQL Command Line Client, which lets you enter SQL commands from a prompt and see the results immediately. (To install MySQL, go to the website mentioned at the start of this paragraph, click the link for the