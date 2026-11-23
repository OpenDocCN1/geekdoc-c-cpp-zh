emulate this DATA step processing stalwart, I decided to develop a solution of my own. The following SQL code emulates the behavior of the FIRST, LAST, and BETWEEN processing.

# SQL Code

```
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
/******************************************************************/
/** ROUTINE....: LAST-BY-GROUP-ROWS *****************************/
/** PURPOSE....: Derive the last (max) row within each **/
/**             by-group using a subquery. *********************/
/******************************************************************/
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
/******************************************************************/
/** ROUTINE....: BETWEEN-BY-GROUP-ROWS **************************/
/** PURPOSE....: Derive all rows between the first (min) row, **/
```