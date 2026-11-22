
## Table 12-2. Long Types Compared to LOBs

| LONG/LONG RAW Type | CLOB/BLOB Type |
| :--- | :--- |
| You may have only one LONG or LONG RAW column per table. | You may have up to 1,000 columns of CLOB or BLOB type per table. |
| User-defined types may not be defined with attributes of type LONG/LONG RAW. | User-defined types may fully use CLOB and BLOB types. |
| LONG types may not be referenced in the WHERE clause. | LOBs may be referenced in the WHERE clause, and a host of functions is supplied in the DBMS_LOB package to manipulate them. |
| LONG types do not support distributed transactions. | LOBs do support distributed transactions. |
| LONG types cannot be replicated using basic or advanced replication. | LOBs fully support replication. |
| LONG columns cannot be in a GROUP BY, ORDER BY, or CONNECT BY, or in a query that uses DISTINCT, UNIQUE, INTERSECT, MINUS, or UNION. | LOBs may appear in these clauses provided a function is applied to the LOB that converts it into a scalar SQL type (contains an atomic value) such as a VARCHAR2, NUMBER, or DATE. |
| PL/SQL functions/procedures cannot accept an input of type LONG. | PL/SQL works fully with LOB types. |
| SQL built-in functions cannot be used against LONG columns (e.g., SUBSTR). | SQL functions may be used against LOB types. |
| You cannot use a LONG type in a CREATE TABLE AS SELECT statement. | LOBs support CREATE TABLE AS SELECT. |
| You cannot use ALTER TABLE MOVE on a table containing LONG types. | You may move tables containing LOBs. |

As you can see, Table 12-2 presents quite a long list; there are many things you just cannot do when you have a LONG column in the table. For all new applications, do not even consider using the LONG type. Instead, use the appropriate LOB type. For existing applications, you should seriously consider converting the LONG type to the corresponding LOB type if you are hitting any of the restrictions in Table 12-2. Care has been taken to provide backward compatibility so that an application written for LONG types will work against the LOB type transparently.

**Note** It almost goes without saying that you should perform a full functionality test against your application(s) before modifying your production system from LONG to LOB types.

## Coping with Legacy LONG Types

A question that arises frequently is, “What is the data dictionary in Oracle?” It is littered with LONG columns, and this makes using the dictionary columns problematic. For example, it is not possible using SQL to search the ALL_VIEWS dictionary view to find all views that contain the text HELLO:

```
EODA@ORA12CR1> select *
  2  from all_views
  3  where text like '%HELLO%';
  where text like "%HELLO%"
  *
ERROR at line 3:
ORA-00932: inconsistent datatypes: expected CHAR got LONG
```

This issue is not limited to the ALL_VIEWS view; many views are affected:

```
EODA@ORA12CR1> select table_name, column_name
  2  from dba_tab_columns
  3  where data_type in ( 'LONG', 'LONG RAW' )
  4  and owner = 'SYS'
  5  and table_name like 'DBA%'
  6  order by table_name;
```

| TABLE_NAME | COLUMN_NAME |
| :--- | :--- |
| DBA_ADVISOR_SQLPLANS | OTHER |
| DBA_ARGUMENTS | DEFAULT_VALUE |
| DBA_CLUSTER_HASH_EXPRESSIONS | HASH_EXPRESSION |
| DBA_CONSTRAINTS | SEARCH_CONDITION |
| DBA_IND_EXPRESSIONS | COLUMN_EXPRESSION |
| DBA_IND_PARTITIONS | HIGH_VALUE |
| DBA_MVIEW_SUBPARTITIONS | HIGH_VALUE |
| DBA_NESTED_TABLES | TABLE_NAME |
| DBA_MVIEW_AGGREGATES | MEASURE |
| DBA_MVIEW_ANALYSIS | QUERY |
| DBA_NESTED_TABLE_COLS | DATA_DEFAULT |
| DBA_OUTLINES | SQL_TEXT |
| DBA_REGISTERED_MVIEWS | QUERY_TXT |
| DBA_REGISTERED_SNAPSHOTS | QUERY_TXT |
| DBA_SNAPSHOTS | QUERY |
| DBA_SQLSET_PLANS | OTHER |
| DBA_SQLTUNE_PLANS | OTHER |
| DBA_SUBPARTITION_TEMPLATES | HIGH_BOUND |
| DBA_SUMMARIES | QUERY |
| DBA_SUMMARY_AGGREGATES | MEASURE |
| DBA_TAB_COLS | DATA_DEFAULT |
| DBA_TAB_COLS_V$ | DATA_DEFAULT |
| DBA_TAB_COLUMNS | DATA_DEFAULT |
| DBA_TAB_PARTITIONS | HIGH_VALUE |
| DBA_TAB_SUBPARTITIONS | HIGH_VALUE |
| DBA_TRIGGERS | TRIGGER_BODY |
| DBA_VIEWS | TEXT |
| DBA_VIEWS_AE | TEXT |
| DBA_ZONEMAPS | QUERY |
| DBA_ZONEMAP_MEASURES | MEASURE |

30 rows selected.

So, what is the solution? If you want to make use of these columns in SQL, then you'll need to convert them to a SQL-friendly type. You can use a user-defined function for doing so. The following example demonstrates how to accomplish this using a LONG SUBSTR function that will allow you to effectively convert any 4,000 bytes of a LONG type into a VARCHAR2 for use with SQL. When you are done, you'll be able to query:

```
EODA@ORA12CR1> select *
2  from (
3  select owner, view_name,
4         long_help.substrb_of( 'select text
5         from dba_views
6         where owner = :owner
7         and view_name = :view_name',
8         1, 4000,
9         'owner', owner,
10        'view_name', view_name ) substr_of_view_text
11  from dba_views
12  where owner = user
13  )
14  where upper(substr_of_view_text) like "%INNER%"
15  /
```

You've converted the first 4,000 bytes of the TEXT column from LONG to VARCHAR2 and can now use a predicate on it. Using the same technique, you could implement your own INSTR, LIKE, and so forth for LONG types as well. In this book, I'll only demonstrate how to get the substring of a LONG type. The package we will implement has the following specification:

```
EODA@ORA12CR1> create or replace package long_help
2  authid current_user
3  as
4  function substrb_of
5         ( p_query in varchar2,
6         p_from in number,
7         p_for in number,
8         p_name1 in varchar2 default NULL,
9         p_bind1 in varchar2 default NULL,
10        p_name2 in varchar2 default NULL,
11        p_bind2 in varchar2 default NULL,
12        p_name3 in varchar2 default NULL,
13        p_bind3 in varchar2 default NULL,
14        p_name4 in varchar2 default NULL,
15        p_bind4 in varchar2 default NULL )
16  return varchar2;
17  end;
18  /
Package created.
```

Note that on line 2, we specify AUTHID CURRENT_USER. This makes the package run as the invoker, with all roles and grants in place. This is important for two reasons. First, we'd like the database security to not be subverted—this package will only return substrings of columns we (the invoker) are allowed to see. Specifically, that means this package is not vulnerable to SQL injection attacks—it is not running as the owner of the package but as the invoker. Second, we'd like to install this package once in the database and have its functionality available for all to use; using invoker rights allows us to do that. If we used the default security model of PL/SQL—definer rights—the package would run with the privileges of the owner of the package, meaning it would only be able to see data the owner of the package could see, which may not include the set of data the invoker is allowed to see.

The concept behind the function SUBSTR_OF is to take a query that selects at most one row and one column: the LONG value we are interested in. SUBSTR_OF will parse that query if needed, bind any inputs to it, and fetch the results programmatically, returning the necessary piece of the LONG value.

The package body, the implementation, begins with two global variables. The G_CURSOR variable holds a persistent cursor open for the duration of our session. This is to avoid having to repeatedly open and close the cursor and to avoid parsing SQL more than we need to. The second global variable, G_QUERY, is used to remember the text of the last SQL query we’ve parsed in this package. As long as the query remains constant, we’ll just parse it once. So, even if we query 5,000 rows in a query, as long as the SQL query we pass to this function doesn’t change, we’ll have only one parse call:

```
EODA@ORA12CR1> create or replace package body long_help
2  as

4     g_cursor number := dbms_sql.open_cursor;
5     g_query  varchar2(32765);
```

Next in this package is a private procedure, BIND_VARIABLE, which we’ll use to bind inputs passed to us by the caller. We implemented this as a separate private procedure only to make life easier; we want to bind only when the input name is NOT NULL. Rather than perform that check four times in the code for each input parameter, we do it once in this procedure:

```
7  procedure bind_variable( p_name in varchar2, p_value in varchar2 )
8  is
9  begin
10     if ( p_name is not null )
11     then
12        dbms_sql.bind_variable( g_cursor, p_name, p_value );
13     end if;
14  end;
15
```

Next is the actual implementation of SUBSTR_OF in the package body. This routine begins with a function declaration from the package specification and the declaration for some local variables. L_BUFFER will be used to return the value, and L_BUFFER_LEN will be used to hold the length returned by an Oracle-supplied function:

```
16  function substr_of
17     ( p_query in varchar2,
18       p_from  in number,
19       p_for   in number,
20       p_name1 in varchar2 default NULL,
21       p_bind1 in varchar2 default NULL,
22       p_name2 in varchar2 default NULL,
23       p_bind2 in varchar2 default NULL,
24       p_name3 in varchar2 default NULL,
25       p_bind3 in varchar2 default NULL,
26       p_name4 in varchar2 default NULL,
27       p_bind4 in varchar2 default NULL )
28

```
