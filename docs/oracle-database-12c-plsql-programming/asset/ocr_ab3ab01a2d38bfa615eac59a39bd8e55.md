```
from ( select b.table_name,
    b.constraint_name,
    max(decode( position, 1, column_name, null )) cname1,
    max(decode( position, 2, column_name, null )) cname2,
    max(decode( position, 3, column_name, null )) cname3,
    max(decode( position, 4, column_name, null )) cname4,
    max(decode( position, 5, column_name, null )) cname5,
    max(decode( position, 6, column_name, null )) cname6,
    max(decode( position, 7, column_name, null )) cname7,
    max(decode( position, 8, column_name, null )) cname8,
    count(*) col_cnt
from ( select substr( table_name,1,30) table_name,
    substr( constraint_name,1,30) constraint_name,
    substr( column_name,1,30) column_name,
    position
from user_cons_columns ) a,
    user_constraints b
where a.constraint_name = b.constraint_name
and b.constraint_type = 'R'
group by b.table_name, b.constraint_name
) cons
where col_cnt > ALL
( select count(*)
from user_ind_columns i,
    user_indexes ui
where i.table_name = cons.table_name
and i.column_name in ( cname1, cname2, cname3, cname4,
    cname5, cname6, cname7, cname8 )
and i.column_position <= cons.col_cnt
and ui.table_name = i.table_name
and ui.index_name = i.index_name
and ui.index_type IN ( 'NORMAL' , 'NORMAL/REV' )
group by i.index_name
)
/
```

| TABLE_NAME | CONSTRAINT_NAME | COLUMNS |
| :--- | :--- | :--- |
| C | SYS_C0061427 | X |

This script works on foreign key constraints that have up to eight columns in them (if you have more than that, you probably want to rethink your design). It starts by building an inline view named CONS in the previous query. This inline view transposes the appropriate column names in the constraint from rows into columns, with the result being a row per constraint and up to eight columns that have the names of the columns in the constraint. Additionally, there is a column, COL_CNT, which contains the number of columns in the foreign key constraint itself. For each row returned, it includes the constraint name and then checks all of the indexes on the table in validity groups processed. It executes in an index that matches columns in the foreign key constraint and then groups them by index name. So, it generates a set of numbers, each of which is a count of matching columns in some index on that table. If the original COL_CNT is greater than all of these numbers, then there is no index on that table that supports that constraint. If COL_CNT is less than all of these numbers, then there is at least one index that supports that constraint. Note the use of the NVL2 function, which we used to “glue” the list of column names into a