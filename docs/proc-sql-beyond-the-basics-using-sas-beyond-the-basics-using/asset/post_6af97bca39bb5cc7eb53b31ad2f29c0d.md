
### Figure 7.8: Many-to-Many Data Relationship

| | Product Number | Product Name | Units | Unitcost | Total_Cost |
|---|---|---|---|---|---|
| 1 | 1110 | Dream Machine | 1 | $3,200.00 | $3,200.00 |
| 2 | 5001 | Spreadsheet Software | 7 | $295.00 | $2,093.00 |
| 3 | 5001 | Spreadsheet Software | 11 | $295.00 | $3,289.00 |
| 4 | 5003 | Wordprocessor Software | 8 | $295.00 | $2,352.00 |
| 5 | 5002 | Database Software | 4 | $399.00 | $1,596.00 |
| 6 | 5006 | Graphics Software | 3 | $299.00 | $897.00 |
| 7 | 1700 | Travel Laptop | 2 | $3,400.00 | $6,800.00 |
| 8 | 1020 | Business Machine | 3 | $3,300.00 | $9,900.00 |
| 9 | 1110 | Dream Machine | 2 | $3,200.00 | $6,400.00 |
| 10 | 5001 | Spreadsheet Software | 3 | $299.00 | $897.00 |
| 11 | 5003 | Wordprocessor Software | 5 | $299.00 | $1,495.00 |
| 12 | 5002 | Database Software | 2 | $399.00 | $798.00 |
| 13 | 1700 | Travel Laptop | 2 | $3,400.00 | $6,800.00 |
| 14 | 1020 | Business Machine | 3 | $3,300.00 | $9,900.00 |
| 15 | 1110 | Dream Machine | 5 | $3,200.00 | $16,000.00 |
| 16 | 5001 | Spreadsheet Software | 9 | $299.00 | $2,691.00 |
| 17 | 5003 | Database Software | 5 | $399.00 | $1,995.00 |
| 18 | 5002 | Wordprocessor Software | 8 | $239.00 | $2,352.00 |
| 19 | 5004 | Graphics Software | 2 | $295.00 | $598.00 |
| 20 | 5001 | Spreadsheet Software | 11 | $299.00 | $3,289.00 |
| 21 | 5002 | Database Software | 5 | $399.00 | $1,995.00 |
| ... | ... | ... | ... | ... | ... |
| 47 | 1700 | Travel Laptop | 7 | $3,400.00 | $23,800.00 |
| 48 | 1700 | Travel Laptop | 4 | $3,400.00 | $13,600.00 |
| 49 | 1700 | Travel Laptop | 5 | $3,400.00 | $17,000.00 |
| 50 | 1700 | Travel Laptop | 2 | $3,400.00 | $6,800.00 |
| 51 | 1200 | Business Machine | 8 | $3,300.00 | $26,400.00 |
| 52 | 5001 | Spreadsheet Software | 3 | $299.00 | $897.00 |
| 53 | 5001 | Spreadsheet Software | 5 | $299.00 | $1,495.00 |
| 54 | 5004 | Graphics Software | 1 | $299.00 | $299.00 |
| 55 | 1700 | Travel Laptop | 4 | $3,400.00 | $13,600.00 |
| 56 | 5001 | Spreadsheet Software | 6 | $299.00 | $1,794.00 |
| 57 | 2102 | Digital Cell Phone | 9 | $175.00 | $1,575.00 |

## Processing First, Last, and Between Rows for BY-and Groups

Occasionally, SAS users might find that the SQL procedure falls short in its ability to offer an “out of the box” solution to a SAS programming technique. As a result, and often out of frustration, users abandon their search for a possible SQL solution, turn instead to a familiar DATA step technique or to one of the many procedures (which often is outside the SQL procedure).

As a case in point, the ability to perform BY-group processing using a DATA step BY statement for identifying FIRST, LAST, and BETWEEN observations is a popular technique with SAS users. Unfortunately, an equivalent process using the SQL procedure either doesn’t exist, or isn’t easy to find. After years of researching and looking unsuccessfully for an SQL technique that would emulate this DATA step processing stalwart, I decided to develop a solution of my own. The following SQL code emulates the behavior of the FIRST, LAST, and BETWEEN processing.

### SQL Code

/** PROGRAM NAME: FIRST-BETWEEN-LAST-ROWS.SAS ***********/
/** PURPOSE......: Derive the first (min) row, last (max) row **/
/**             and between rows for each by-group using **/
/**             subqueries. *******************************/
/** AUTHOR.....: Kirk Paul Lafler *************************/
/** DATE WRITTEN: June 4, 2012 ****************************/
/******************************************************************/
/** ROUTINE....: FIRST-BY-GROUP-ROWS ***************************/
/** PURPOSE....: Derive the first (min) row within each **/
/**             by-group using a subquery. *********************/
/******************************************************************/
```
proc sql;
   create table first_bygroup_rows as
   select custnum,
          prodnum,
          units,
          unitcost,
          'FirstRow' as ByGroup
   from purchases P1
   where prodnum =
         (select min(prodnum)
          from purchases P2
          where P1.custnum = P2.custnum)
   order by custnum, prodnum;
```

/******************************************************************/
/** ROUTINE....: LAST-BY-GROUP-ROWS *****************************/
/** PURPOSE....: Derive the last (max) row within each **/
/**             by-group using a subquery. *********************/
/******************************************************************/
```
create table last_bygroup_rows as
   select custnum,
          prodnum,
          units,
          unitcost,
          'LastRow' as ByGroup
   from purchases P1
   where prodnum =
         (select max(prodnum)
          from purchases P2
          where P1.custnum = P2.custnum)
   order by custnum, prodnum;
```

/******************************************************************/
/** ROUTINE....: BETWEEN-BY-GROUP-ROWS **************************/
/** PURPOSE....: Derive all rows between the first (min) row, **/
/** and the last (max) row within each by-group */
/******************************************************************** using a subquery.
******************************************************************** */
```
create table between_bygroup_rows as
select custnum,
       prodnum,
       units,
       unitcost,
       min(prodnum) as Min_Prodnum,
       max(prodnum) as Max_Prodnum,
       'BetweenRow' as ByGroup
from purchases
group by custnum
having CALCULATED min_Prodnum NOT =
       CALCULATED max_Prodnum AND
       prodnum
       =
       CALCULATED max_Prodnum NOT = prodnum
order by custnum, prodnum;
```

/********************************************************************/
/** ROUTINE.....: CONCATENATE-FIRST-BETWEEN-LAST                    **/
/** PURPOSE.....: Concatenate the results from the first (min)      **/
/**               row, between rows, and last (max) row within      **/
/**               each by-group using UNION ALL set operators.      **/
/********************************************************************/
```
create table first_between_last_rows as
select custnum,
       prodnum,
       units,
       unitcost,
       bygroup
from first_bygroup_rows
UNION ALL
select custnum,
       prodnum,
       units,
       unitcost,
       bygroup
from between_bygroup_rows
UNION ALL
select custnum,
       prodnum,
       units,
       unitcost,
       bygroup
from last_bygroup_rows;
```

/********************************************************************/
/** ROUTINE.....: PRINT-FIRST-BETWEEN-LAST                          **/
/** PURPOSE.....: Print the results from the first (min) row,       **/
/**               between rows, and last (max) row within each      **/
/**               by-group using a select query.                    **/
/********************************************************************/
```
/**********************************************************************/
reset number;
select *
from first_between_last_rows;
quit;
```

### Results

The results for the FIRST, LAST, and BETWEEN rows are displayed in Figure 7.9 through Figure 7.11.

### Figure 7.9: FIRST. Rows Results

|   | Custnum | Prodnum | Units | Unitcost | ByGroup   |
|---|---------|---------|-------|----------|-----------|
| 1 | 101     | 1200    | 3     | $3,300.00 | FirstRow  |
| 2 | 201     | 1700    | 3     | $3,400.00 | FirstRow  |
| 3 | 301     | 2102    | 8     | $175.00   | FirstRow  |
| 4 | 401     | 1200    | 6     | $3,300.00 | FirstRow  |
| 5 | 501     | 1700    | 4     | $3,400.00 | FirstRow  |
| 6 | 701     | 1110    | 2     | $3,200.00 | FirstRow  |
| 7 | 801     | 2102    | 5     | $175.00   | FirstRow  |
| 8 | 901     | 1110    | 5     | $3,200.00 | FirstRow  |
| 9 | 1001    | 1700    | 5     | $3,400.00 | FirstRow  |
| 10| 1101    | 1700    | 2     | $3,400.00 | FirstRow  |
| 11| 1201    | 1200    | 8     | $3,300.00 | FirstRow  |
| 12| 1301    | 1700    | 3     | $3,400.00 | FirstRow  |
| 13| 1401    | 2102    | 7     | $175.00   | FirstRow  |
| 14| 1601    | 1700    | 7     | $3,400.00 | FirstRow  |
| 15| 1701    | 1110    | 1     | $3,200.00 | FirstRow  |
| 16| 1801    | 1700    | 4     | $3,400.00 | FirstRow  |
