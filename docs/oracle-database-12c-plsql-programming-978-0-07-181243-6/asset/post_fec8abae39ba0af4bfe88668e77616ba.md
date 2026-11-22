
![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1119_0.png)

## Glossary

This glossary is intended to help you quickly reference and understand terminology that you encounter throughout this book. Many of these terms are defined in the book, but this glossary provides a central place to quickly look up a term. Some of these terms have varying meanings in mathematics and computer science; the definitions you'll find here are applicable in the context of database management systems and entity relationship diagramming for database instances.

**0NF** Acronym for zero normal form. A 0NF table is one whose normalization level is not normalized, which means that the collection of columns may result in nonunique rows and that any column may contain nonatomic values (composites of two or more values).

**1NF** Acronym for first normal form. A 1NF table is one whose columns hold only atomic values and whose rows are unique because the list of all columns guarantees unique rows.

**2NF** Acronym for second normal form. A 2NF table is one that meets 1NF rules and contains no partial dependency. A partial dependency exists when the table has a composite primary key (made up of two or more columns and chosen from possible candidate keys as a natural primary key) or when any non-key column in the table depends on only part of the composite primary key. The presence of a partial dependency in a table's design establishes it as a 1NF table. Moving a table from 1NF to 2NF typically requires that you divide the table into two tables, because the partial dependency indicates the initial table's design contains more than a single subject-fact or theme. After removing the column from the composite natural primary key, you should check whether the natural key truly resolves uniqueness with the remaining columns. The remaining columns should describe uniqueness of the table's single subject-fact or theme. If they (the remaining columns) do, you have a good natural key for the table from a design perspective. While a valid natural key becomes a candidate key that you may select as the primary key, you should always add a surrogate key as the primary key.

**3NF** Acronym for third normal form. A 3NF table is one that meets 2NF rules and contains no transitive dependency. A transitive dependency exists when the table has a non-key column that depends on another non-key column for context. The presence of a transitive dependency means the table is in 2NF. Moving a table with a transitive dependency from 2NF to 3NF requires removing both the dependent column and the column that it is dependent on. The column through which the transitive dependency exists should become the natural key of a new table, and the dependent column should become a non-key column in that new table. During early design, it is possible that more than one transitive dependency may exist. You should repeat the process for all transitive dependencies.

**actual parameter list** The call parameter list, or the arguments that you pass to the subroutine. Pass-by-value arguments can be literals or variables, while pass-by-reference arguments must be variables.

**aggregate function** A function that adds or calculates a single result for a set of values. When an aggregate function occurs in a SELECT statement, you must also provide a GROUP BY clause to instruct SQL to assign a single copy of nonaggregate result columns to each row of an aggregated result.

**aggregate result set** A SQL result set that has been aggregated through the use of an aggregation function. Most aggregate result sets hold a combination of aggregate and nonaggregate results. The nonaggregate result columns must be qualified in a GROUP BY clause because they become the determinant for the aggregation. More or less, SQL returns rectangular result sets that are determined by the number of columns across the X axis and the number of rows across the Y axis. The GROUP BY clause ensures that the many rows of repeating values are collected and represented as a single row value with the aggregated row.

**anomaly** A deviation from the common rule, type, arrangement, or form; or an incongruity or inconsistency.

**array** A collection of a specific set of things, which are typically unique. The things share one thing, the data type of the collection. Unlike a list, which has no limit, the number of elements in an array may grow over time only to the maximum number of elements specified when you defined the array's maximum size.

**association operator** An operator, represented by the symbol =>, that lets you perform named notation calls. Named notation lets you call a formal parameter list in an order of your choice by pairing the formal parameter name with the call value or variable.

**association table** A table designed to hold two or more foreign keys and enable resolving logical relationships into physical relationships. An association table is also called a _translation table_, and the terms are interchangeable.

**attribute** A specification that describes an object or element; in database modeling and theory, refers to a column in a table. _Attributes_ (or column) describes elements in the row, where the row also can be called a tuple or object instance. (See the _column_ definition for more details on the importance of attributes.) _Attributes_ also applies to instance variables inside an object type, and they are interchangeably labeled as _fields_.

**Attribute Data Type (ADT)** A collection of scalar data types. ADT is a generic way of referring to a varray or nested table collection.

**attribute domain** The possible values that fit within an attribute. The domain of male and female represents the classic choices in a traditional gender column, while the domain of male, female, or other (third gender) represents the choices in a more modern gender column. The possible choices (or values) define the domain of the column, and you can restrict the domain values through database-level constraints.

**balanced tree (B-tree)** The most common type of database index, an ordered list of values divided into ranges. A key belongs to a range of rows, and the key lets the index find rows more quickly in any table than would a full table scan of the data.

**branch block** A component of a B-tree index. There are three types of branch blocks: a _root branch block_ holds a list of index values from the leftmost branch-level block; a _branch-level block_ holds a list of index values for the next level of blocks; and a _leaf block_ holds a list of index values that points to values.

**branch-level block** A component of a B-tree index that isn't a root branch and holds a list of index values for the next level of blocks.

**binary relationship** A reciprocal set of relations between two things. In databases, the two things are tables, and the relation is between rows (or instances) of tables or views (where views are semipermanent result sets or temporary result sets). There are two physical binary relationships. The one-to-one and one-to-many binary relationships are physical relationships between two tables, or two rows in the same table for recursive relationships.

A one-to-one binary relationship between tables means one row in one table relates to one row in another table through a relationship. One row holding a primary key column qualifies as one half of the relationship, and a copy of the primary key column’s value, a foreign key column, qualifies as the other half. In a one-to-one binary relationship, which row holds the primary key doesn’t matter technically. However, if you choose the wrong one, changing it later when the relationship evolves to a one-to-many relationship can be expensive in both time and resources.

A one-to-many binary relationship between tables means one row holds a primary key column and another row holds multiple copies of the same primary key values as a foreign key column. In essence, the one-side donates a copy of itself to enable a join on the equality of values—an equijoin. Some references describe the primary to foreign key relationship as the one-side donating a copy to the many-side (albeit in rare cases the many-side can be the other one-side of the relationship).

It is also possible to have a recursive or self-referencing relationship between two copies of the same table. Such a relationship exists within a single table when it holds columns for both the primary key and the recursive foreign key. This lets any row match to one or more rows in the same table when you use table aliases in a join statement.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1122_0.png)

> **NOTE**
> A self-referencing relationship may resolve between two different rows or two copies of the same row.

There are also many-to-many relationships, but they’re logical binary relationships because you can’t implement a many-to-many relationship in a physical binary relationship. All many-to-many relationships require intermediate tables that hold copies of the respective primary keys in the same row. The row provides the mapping between the related rows of the two subject-fact or theme tables.

**call parameter list** The actual parameter list; see actual parameter list.

**candidate key** A unique key that you may choose as a primary key. Unique keys are one or more attributes (or elements) of a row that uniquely identify a tuple (or object instance).

**Cartesian product** The classic set theory term for a cross join operation, which is when one row from a set is joined with all rows of another set.

**character classes** Groups or ranges of characters. You can represent them by enumeration (listing them explicitly) between square brackets or by using a dash character-class metacharacter between the starting and ending characters in a class. Enumeration looks like [ABCDEabcde012345], and a range looks like [A–Ea–e0–5]. Character classes also can be represented as POSIX portable character classes, like [:alnum:] for alphanumeric characters, as qualified by the NLS_LANG environment variable.
