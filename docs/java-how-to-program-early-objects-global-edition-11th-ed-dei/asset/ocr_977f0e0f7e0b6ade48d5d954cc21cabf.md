+   l) A(n) ______ object is used to submit a query to a database.
+   m) Unlike a ResultSet object, ______ and ______ objects are scrollable and updatable by default.
+   n) ______, a disconnected RowSet, caches the data of a ResultSet in memory.

# Answers to Self-Review Exercise

24.1 a) SQL. b) rows, columns. c) ResultSet. d) primary key. e) WHERE. f) ORDER BY. g) joining.
h) database. i) foreign key. j) DriverManager, getConnection. k) Connection. l) Statement.
m) JdbcRowSet. CachedRowSet. n) CachedRowSet.

# Exercises

+   24.2 (Query Application for the books Database) Using the techniques shown in this chapter, define a complete query application for the books database. Provide the following predefined queries:
+   a) Select all authors from the authors table.
+   b) Select a specific author and list all books for that author. Include each book's title, year and ISBN. Order the information alphabetically by the author's last name, then by first name.
+   c) Select a specific title and list all authors for that title. Order the authors alphabetically by last name then by first name.
+   d) Provide any other queries you feel are appropriate.

Display a ComboBox with appropriate names for each predefined query. Also allow users to supply their own queries. A ComboBox is similar to a JList view, but displays its items in a drop-down list.

+   24.3 (Data-Manipulation Application for the books Database) Define a data-manipulation application for the books database. The user should be able to edit existing data and add new data to the database (obeying referential and entity integrity constraints). Allow the user to edit the database in the following ways:
+   a) Add a new author.
+   b) Edit the existing information for an author.
+   c) Add a new title for an author. (Remember that the book must have an entry in the AuthorISBN table.)
+   d) Add a new entry in the AuthorISBN table to link authors with titles.

+   24.4 (Employee Database) In Section 10.5, we introduced an employee-payroll hierarchy to calculate each employee's payroll. In this exercise, we provide a database of employees that corresponds to the employee-payroll hierarchy. (A SQL script to create the Employees database is provided with the examples for this chapter.) Write an application that allows the user to:
+   a) Add employees to the Employee table.
+   b) Add payroll information to the appropriate table for each new employee. For example, for a salaried employee add the payroll information to the SalariedEmployees table.

Figure 24.35 is the entity-relationship diagram for the employees database.

+   24.5 (Employee Database Query Application) Modify Exercise 24.4 to provide a ComboBox and a TextArea to allow the user to perform a query that is either selected from the ComboBox or input into the TextArea. Sample predefined queries should include:
+   a) Select all employees working in department SALES.
+   b) Select hourly employees working over 30 hours.
+   c) Select all commission employees in descending order of the commission rate.