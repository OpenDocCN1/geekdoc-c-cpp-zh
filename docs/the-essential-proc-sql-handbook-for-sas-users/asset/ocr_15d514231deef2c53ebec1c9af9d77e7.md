Although the PROC SQL INSERT statement may be used to add rows to a table or data set, a VALUES keyword is required for each row and the complete record must be enclosed in parentheses. In addition, all character and missing variables must be enclosed in quotation marks. Because many files that are imported contain, at best, a delimiter between fields, the added syntax required by the INSERT statement can significantly add to the workload of data imports.

The SAS DATA step is your only solution if you are attempting to import fixed-width columnar data into SAS. PROC SQL does not allow for positional column references in the INSERT statement.

# ## The PROC SQL advantage

SQL is an important component of every database today regardless of its function. It is used for transactional databases as well as data warehouses and data marts supporting data mining activities. The effort you put into learning PROC SQL in SAS provides you with a skill that can be used in environments other than SAS. Once you've completed this book, you will be ready to tackle reporting, table creation, and maintenance in any database system your company decides to implement.