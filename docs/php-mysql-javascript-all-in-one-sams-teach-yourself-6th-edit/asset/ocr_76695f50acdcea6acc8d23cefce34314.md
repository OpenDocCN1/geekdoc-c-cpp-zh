# # CHAPTER 17
# Learning Basic SQL Commands

# ## What You'll Learn In This Chapter:

+   - The basic MySQL data types
+   - How to use the CREATE TABLE statement to create a table
+   - How to use the INSERT statement to enter records
+   - How to use the SELECT statement to retrieve records
+   - How to use basic functions, the WHERE clause, and the GROUP BY clause in SELECT expressions
+   - How to select from multiple tables, using JOIN or subselects
+   - How to use the UPDATE and REPLACE statement to modify existing records
+   - How to use the DELETE statement to remove records
+   - How to use string functions built in to MySQL
+   - How to use date and time functions built in to MySQL

The preceding chapter explained the basics of the database design process, and this chapter provides a primer on basic SQL syntax, which you use to create and manipulate your MySQL database tables. This is a hands-on chapter, and it assumes that you can issue queries directly to MySQL, either through the MySQL command-line interface or through another management interface such as phpMyAdmin, which is included in the XAMPP installation provided through the Quick Start process in Appendix A, “Installation QuickStart Guide with XAMPP.”

Although this might not be the most exciting chapter in the book, it does show you many basic and functional examples of elements you’ll use throughout the rest of your work, as you issue these same queries with PHP to create dynamic applications.

# ## Learning the MySQL Data Types

Properly defining the fields in a table is important to the overall optimization of your database. You should use only the type and size of field you really need to use; do not define a field as 10 characters wide if you know you’re only going to use two characters—that’s eight extra