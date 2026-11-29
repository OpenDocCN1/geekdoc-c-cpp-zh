Tip: This example includes an INSERT statement that was used to populate the new table to generate a report illustrating the new labels and formats. More information is provided on the INSERT statement later in this chapter.

The use of column modifiers offers several advantages as seen in the previous example. The SELECT statement needed to generate the report has been greatly simplified because the burden of labeling and formatting has been removed from the user. Moreover, consistent labels and formats will be applied to every report generated from the table.

Tip: Column modifiers can be assigned to columns after a table has been created through the ALTER TABLE statement covered later in this chapter.

Column modifiers can be overridden through the assignment of a new attribute in a SELECT clause.

# Constraints

The CREATE TABLE statement allows for two forms of constraint specification, in-line and out-of-line. In-line constraints are those that are specified on the same line as the column name and column modifiers. Out-of-line constraints are specified after all columns have been set out.

# In-line constraint specification

General form:

```
CREATE TABLE table-name
( column-name data type <column modifier> <column-constraint>
<, ...>
);
```

Column constraints:

```
PRIMARY KEY <message-options>
```

```
FOREIGN KEY references <table-name>
<ON UPDATE referential-action
ON DELETE referential-action
message-options>
```

```
CHECK (WHERE clause criteria) <message-options>
```

```
NOT NULL <message-options>
```

```
UNIQUE <message-options>
```