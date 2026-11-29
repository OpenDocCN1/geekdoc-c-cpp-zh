other information associated with the stock are included in reports. It also keeps storage requirements in check because the main table stores only a code matching an entry in the validation table rather than all the details associated with the item.

**Tip:** Validation code tables are ideal for interactive applications because the drop-down menus can be populated with labels or codes from the table.

Foreign keys are implemented in data warehouses to establish relationships between fact and dimension tables. Fact tables store measured data while dimension tables provide descriptive details relating to codes stored in dimension tables. The validation code tables referred to here would be dimension tables in a data warehouse.

**Tip:** If you work with a data warehouse, you may have heard of star and snowflake schemas. These are commonly used models that rely heavily on foreign and primary key relationships between dimension and fact tables.

# ## UNIQUE constraint

A UNIQUE constraint forces each entry in the column to be distinct within the column. PRIMARY KEY constraints are also UNIQUE constraints by default. UNIQUE constraints may be applied to either one column or a combination of two or more columns in a table. A single table may have several UNIQUE constraints defined.

**Tip:** What is the difference between a PRIMARY KEY and a UNIQUE constraint? Both constraints automatically generate indexes and prevent duplicate values in a column or combination of columns. However, a table may have only a single PRIMARY KEY while any number of UNIQUE constraints is allowed. UNIQUE constraints also allow a single null value within the column or columns while PRIMARY KEY constraints do not.

The creation of a UNIQUE constraint on a column that contains a null or missing value causes an interesting situation. In the SAS System, numeric null values are less than or smaller than all of the non-null values; character null values are designated by a string of blanks. Each of these representations of a null value is still a form of value. Therefore, a column with a UNIQUE constraint will allow one null value within that column.

# ## CHECK constraint

A CHECK constraint is a criterion against which an incoming value is verified. It is similar to a WHERE clause on a SELECT statement or an IF statement in Base SAS.

Any number of CHECK constraints can be included in a single table. The CHECK constraint may reference more than one column in a table.