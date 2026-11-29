# ## 6.1 Methods for Combining Tables

In SAS Enterprise Guide, there are two basic ways to combine data tables: appending and joining. You append when the tables contain the same (or almost the same) columns. You join when the tables contain the same (or almost the same) rows. This section describes, in general terms, what happens when you combine tables.

**Appending tables** Appending tables is like stacking them. It only makes sense to append tables if they have columns in common. Appending tables is done with the Append Table task, which is described in the next section.

![](bbox=[0.2, 0.29, 0.47, 0.41])

Chapter 6

**Joining tables** To join tables together, the tables need to have a column (or set of columns) that can be used to match rows. You do not need to specify whether the match is one-to-one, one-to-many, or many-to-many—SAS Enterprise Guide determines this automatically. Joining tables is done in the Query Builder, which is described in section 6.3.

![](bbox=[0.2, 0.5, 0.47, 0.565])

**One-to-one match** In a one-to-one match, one row from the first table is joined with one row from the second table. The values for the common column are unique in both tables.

![](bbox=[0.2, 0.58, 0.47, 0.655])

**One-to-many match** In a one-to-many match, one row from the first table is joined with multiple rows from the second table. The values for the common column are unique in only one table.

![](bbox=[0.2, 0.67, 0.47, 0.75])

**Many-to-many match** In a many-to-many match, the values for the common column are not unique in either table. Each row in the first table is joined with all the matching rows from the second table.