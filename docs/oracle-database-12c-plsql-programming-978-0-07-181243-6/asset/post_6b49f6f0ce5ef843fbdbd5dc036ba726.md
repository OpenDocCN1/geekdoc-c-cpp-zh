
Another implementation updates the foreign key value to a null value when the row containing the primary key is deleted. Like the other options, you can't update the primary key column value. This doesn't work when a foreign key column has a column-level NOT NULL constraint. In that case, any attempt to delete the row holding the primary key raises an ORA-01407 error, which reports that the foreign key column can't be changed to a null value.

You can disable a foreign key constraint in an Oracle database. This would let a DELETE statement remove the row that has a primary key value with dependent foreign key values. Enabling the foreign key constraint after deleting the row with the primary key raises an ORA-02298 error. The error indicates that the database can't validate the rule that the constraint supports, which is that every foreign key value must be found in the primary key.

The Oracle database also requires that you add foreign key constraints as out-of-line constraints when creating a table. This means that foreign key constraints are treated as table constraints. You can add self-referencing foreign key constraints during table creation, but inserting values requires that the first row insertion validates its foreign key against the primary key value in the same row. This means the first row must have the same value for the primary and foreign key column or set of columns.

You can also find foreign keys in the CDB_DBA, ALL_USER_CONSTRAINTS, or USER_CONS_COLUMNS administrative views.

```sql
SQL> COL c_source FORMAT A38 HEADING "Constraint Name: | Table.Column"
SQL> COL r_column FORMAT A38 HEADING "References: | Table.Column"
SQL> SELECT uc.constraint_name || CHR(10)
2   || '(' || ucc1.TABLE_NAME || '[' || ucc1.column_name || ']' || ') c_source
3   |
4   || 'REFERENCES' || CHR(10)
5   || '(' || ucc2.TABLE_NAME || '[' || ucc2.column_name || ']' || ') r_column
6   FROM user_constraints uc
7   , user_cons_columns ucc1
8   , user_cons_columns ucc2
9   WHERE uc.constraint_name = ucc1.constraint_name
10  AND uc.r_constraint_name = ucc2.constraint_name
11  AND uc.CONSTRAINT_TYPE = 'R'
12  ORDER BY ucc1.TABLE_NAME
13  , uc.constraint_name;
```

This is similar to the other queries against the database catalog. The only difference is that the constraint type value narrows it to referential integrity.

## CHECK Constraints

CHECK constraints let you verify the value of a column during an insert or update. A CHECK constraint can set a boundary, such as the value can't be less than, greater than, or between certain values. This differs from the boundary condition imposed by foreign key constraints because CHECK constraints qualify their boundaries rather than map them to dynamic values in an external table.

As mentioned earlier in the NOT NULL constraint discussion, you can use a CHECK constraint to guarantee NOT NULL behaviors, but that is considered bad practice. Boundary conditions on the value of a column are typically column-level constraints. You also have set membership conditions. This type of validation works against a set of real numbers, characters, or strings.

Beyond the column-level role of a CHECK constraint, there are boundary and set membership conditions where the comparison values are the values of other columns in the same row. When the boundaries are set by the values of other columns in the same row, a CHECK constraint becomes a row-level constraint.

A simple boundary or set element example can also apply to row-level constraints. A row-level CHECK constraint can disallow the insertion of a null value when another column in the same row would also contain a null value. (A business rule that illustrates this type of need would be a menu item table that has separate columns that classify whether an item belongs on the breakfast, lunch, or dinner menu.)

Beyond boundary and set membership CHECK constraints are complex business rule conditions that involve checking multiple other columns for sets of business rules. These complex CHECK constraints are powerful tools, and in some cases are relegated to database triggers because not all databases implement CHECK constraints. Row-level constraints must be implemented in database triggers when CHECK constraints aren't supported in a database management system.

Basketball scoring provides a nice business rule for illustrating a row-level CHECK constraint that is complex. When a player scores a field goal from a shooting position beyond the 3-point boundary, the goal is worth 3 points. Any other basket is worth 2 points, unless it is a free throw. Free throws are worth 1 point. Let's assume the table designed to record points during the game contains the following three columns:

- An optional column (that is null allowed) records whether the basket was made from beyond the 3-point boundary; you enter an X when the condition was met: a field goal.
- An optional column (again, null allowed) records whether a basket was a free throw; you enter an X when the condition is met.
- A mandatory column for the number of points is constrained by values in the optional columns for a field goal and a free throw. When the field goal column contains an X, you enter a 3. When the free throw column contains an X, you enter 1. When neither contains an X, you enter 2.

A hidden rule in the foregoing business logic is that an X can be inserted or updated in the 3-point boundary column only when the free throw column is null, and vice versa. It's hidden because it doesn't change the entry of a value for the points scored, only the entry of the Xs in the same row. You would implement CHECK constraints on the field goal and free throw columns that would verify that the other column is null before allowing the insertion of a value in the respective column.

Oracle supports boundary constraints, set membership conditions, and complex logic CHECK constraints. This means you can avoid writing database triggers for many row-level constraints, which makes implementation actions easier.

The query for a NOT NULL constraint works for all CHECK constraints. You can find the rule enforced by a CHECK constraint in the search_condition column of the ALL_DBA or USER_CONSTRAINTS view.

## Security Hardening

This section discusses the following methods of hardening your database against attacks:

- Oracle Audit Vault and Database Firewall
- Password hardening
- Listener hardening

> **NOTE**
> For an exhaustive discussion of the technical aspects of database security, see Effective Oracle Database 12c Security by Design, by David Knox (Oracle Press, 2014). David's book is not intended to discuss logistical problems.

### Categories of Attackers

For the past several years, the Verizon RISK Team has been publishing an annual Data Breach Investigations Report (DBIR). This report breaks down major data breaches by identifying the following: who is behind the data breaches, how the breaches occurred, what commonalities exist between the breaches, and where mitigation efforts should be focused. Verizon is not the only publisher of this kind of report, but its report is always very good.

Figure A-5 represents a compilation of the data reporting sources of attack from the past five years of the Verizon DBIR. It is interesting to see that employee and partner attacks have virtually been eliminated. Contrariwise, criminal attacks have grown steadily. This group comprises activists who wish to expose or embarrass whomever their nemesis is, or desire to cripple financial or utility networks for terrorist purposes. Whatever the reason, they want your data and they are spending millions of dollars per year to get at it.

One of the most common reasons attackers are able to breach data is the use of default or weak passwords. Modern hackers typically use malware or brute-force techniques to discover accounts that have weak or well-known passwords.

Database hackers are very sophisticated and professional in their work, spending many hours gaining footholds in your network and researching it. Then, in one fell-swoop, they snatch your most valuable data and cover up their tracks.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_705_0.png)

FIGURE A-5. Identifying the major source of data breaches
