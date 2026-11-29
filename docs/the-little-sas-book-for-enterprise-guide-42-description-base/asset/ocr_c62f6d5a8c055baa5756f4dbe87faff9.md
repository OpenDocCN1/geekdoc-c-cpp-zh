When you join tables together, one table may have rows that do not match any rows contained in the other table. By default, any non-matching rows are deleted. In the Query Builder, you can control which rows end up in the new table based on which table they came from. The Query Builder illustrates this with a join indicator (also known as a Venn diagram). The join indicator consists of two circles representing the two tables. The shaded areas show the parts of the tables that will be kept. You can choose different kinds of joins including inner joins, left joins, right joins, and full outer joins. Controlling the type of join is discussed in section 6.4.

The following graphics all show a one-to-one join, but the join has been modified so that different rows are included in the results.

**Inner joins** An inner join ⨝, the default, keeps only rows that match.

**Left joins** In a left join ⨝, all rows from the table on the left are kept even if they do not have a match in the other table.

**Right joins** In a right join ⨝, all rows from the table on the right are kept even if they do not have a match in the other table.

**Full outer joins** In a full outer join ⨝, all rows are kept from both tables.