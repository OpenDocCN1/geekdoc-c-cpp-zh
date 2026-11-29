+   - In systems that don't support the ON clause, inner and outer join criteria are specified in a WHERE clause.
+   - Join processing may be passed to the DBMS if the SQL optimizer determines that performance would be improved. Information on the SQL optimizer is included in Chapter 6, "Creating and Managing Tables and Views."
+   - The OUTER UNION set operator is not an ANSI SQL-92 standard. Refer to Appendix C, "Information for Database Users," for more information.

# # Chapter 6: Creating and Managing Tables and Views

# ## CREATE statement

+   - A CREATE statement is used to generate tables, views, and indexes.
+   - Several forms of the CREATE statement are available for tables. An empty table may be created through the definition of a structure, or an existing table may be used as a template. However, often a table is created from selected columns in one or more existing tables and populated with data from those tables.
+   - The CREATE statement for views may include the USING clause, embedding a LIBNAME statement into the view. Each time the view is accessed, the libref is assigned automatically.
+   - Constraints such as primary and foreign keys may be defined for a table using in-line or out-of-line syntax. Names can be associated with a constraint only when using the out-of-line syntactical form.
+   - Labels and formats for each column in a table may be assigned at the time the table is created.

# ## Indexes

+   - Indexing one or more columns in a table may significantly improve query performance. However, indexes are updated automatically each time existing values in the column upon which the index is built is modified or new values are added.
+   - Indexes are automatically created for primary key, foreign key, and unique constraints.