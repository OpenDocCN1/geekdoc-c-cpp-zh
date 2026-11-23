transform multiple tables. The SQL procedure supports four categories of data relationships:
one-to-one, one-to-many, many-to-one, and many-to-many, where each category is classified by
how the rows in each table relate to one another.

One-to-one relationships represent the simplest of join operations. It's characterized by the tables
that have a BY-group column with no repeats of BY-values (a unique BY-column) in any of the
tables. It assumes that the rows of data in each table are in the exact same relative order, where
the combined results will comprise row one in table one with row one in table two, row two in table
one with row two in table two, row three in table one with row three in table two, and so on.

One-to-many and many-to-one relationships are no more complicated than one-to-one
relationships, and are easily represented by the SQL procedure. These types of relationships are
characterized by one table having no repeats of BY-values and the other table having one or more
repeats of BY-values.

Many-to-many relationships can be a bit more complicated than one-to-one, one-to-many, and
many-to-one relationships. Many-to-many relationships are characterized by all tables having one
or more repeats of by-values. There are notable advantages of using the SQL procedure to perform
these types of joins. First, the column names from the source tables do not have to be identically
named. Second, pre-sorting the tables is not necessary because the SQL optimizer will determine
whether any indexes are available (see Chapter 6, “Modifying and Updating Tables and Indexes”)
or if ordering the data is necessary using an implied ORDER BY clause.

Additional topics and examples include subqueries and set operations such as UNION,
INTERSECT, and EXCEPT operators. Table 7.2 presents the various types of complex queries that
are available in the SQL procedure.

# Table 7.2: Types of Complex Queries

| Query Type | Description |
|---|---|
| Cartesian Product or Cross Join | A join that creates a table that represents all of the combinations of rows and columns from two or more tables. It is represented by the absence of a WHERE clause. |
| Inner Joins | A join that only retrieves rows with matching values from two or more tables (maximum of 256 tables). This type of join is referred to as a conventional type of join. |
| Equijoin | A join with an equality condition (for example, equal sign “=”) specified between columns in two or more tables. |
| Non-Equijoin | A join with an inequality condition (for example, NE, >, <) specified between columns in two or more tables. |
| Reflexive or Self Join | A join that combines a table with itself. |