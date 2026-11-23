+   Set Operators and Precedence....................................................272
+   Accessing Rows from the Intersection of Two Queries.......................272
+   Accessing Rows from the Combination of Two Queries ......................274
+   Concatenating Rows from Two Queries .........................................276
+   Comparing Rows from Two Queries .............................................278
+   Complex Query Applications ....................................................280
+   One-to-One, One-to-Many, Many-to-One, and Many-to-Many Relationships 280
+   Processing First, Last, and Between Rows for BY-and Groups............285
+   Determining the Number of Rows in an Input Table..........................290
+   Identifying Tables with the Most Indexes .....................................291
+   Summary ..............................................................................293

# Introduction

In previous chapters, our discussion of queries was confined to a single table referenced with a SELECT statement. The real strength of the relational approach is the ability it gives to constructing queries that refer to several tables or even to other queries. These types of queries are referred to as complex queries. PROC SQL supports coding constructs for inner and outer joins consisting of multiple tables, implementing queries that control other queries through a process known as nesting, and combining output as a single table from multiple queries.

# Introducing Complex Queries

Let's look at queries of a more complex nature that utilize all the features of the SQL procedure. Four complex query constructs are illustrated in this chapter.

# Inner Joins

A maximum of 256 tables can be referenced in a FROM and optional WHERE clause of a SELECT statement.

# Outer Joins

A maximum of two tables are referenced in a FROM and ON clause of a SELECT statement.

# Subqueries

A query is embedded (nested) in the WHERE clause of a main query.