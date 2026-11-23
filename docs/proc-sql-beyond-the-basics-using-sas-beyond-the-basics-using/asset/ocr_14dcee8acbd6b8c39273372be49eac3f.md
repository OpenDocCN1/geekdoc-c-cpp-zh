Views are also beneficial when queries or subqueries are repeated a number of times throughout an application. In these situations, the addition of a view enables a change to be made only once, which improves your productivity through a reduction in time and resources. The creation of view libraries should be considered so that users throughout an organization have an easily accessible array of productivity routines as they would a macro.

# What Views Aren't

Views are not tables, but they are file constructs that contain compiled code that access one or more underlying tables. Because views do not physically store data, they are referred to as “virtual” tables. Unlike tables, views do not physically contain or store rows of data. Views, however, do have a physical presence and take up space. Storage demands for views are minimal because the only portion saved is the SELECT statement or query itself. Tables, on the other hand, store one or more rows of data and their attributes within their structure.

Views are created with the CREATE VIEW statement while tables are created with the CREATE TABLE statement. Because you use one or more underlying tables to create a virtual (derived) table, views provide you with a powerful method for accessing data sources.

Although views have many unique and powerful features, they also have pitfalls. First, views generally take longer to process than tables. Each time a view is referenced, the current underlying table or tables are accessed and processed. Because a view is not physically materialized until it is accessed, higher utilization costs can be expected, particularly for larger views. Also, because a view is not a data file (table) and does not contain data, an index cannot be created for a view. However, if a view is created from a data file that has a defined index, then the SQL optimizer might attempt to use the index when processing its associated WHERE clause expression. Finally, if the results of a view are used several times in the same program, it might be more efficient to save and reuse a copy of the results in a table, thereby avoiding the re-execution (materialization) of the view multiple times.

# Types of Views

Views can be designed to achieve a number of objectives:

+   - Reference a single table
+   - Produce summary data across a row
+   - Conceal sensitive information
+   - Create updatable views
+   - Grouped data based on summary functions or a HAVING clause
+   - Use set operators
+   - Combine two or more tables in join operations
+   - Nest one view within another view