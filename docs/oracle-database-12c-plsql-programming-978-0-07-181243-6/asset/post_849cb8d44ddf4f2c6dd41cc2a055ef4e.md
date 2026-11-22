
4 CURSOR c
5 ( cv_low_id NUMBER
6 , cv_high_id NUMBER) IS
7 SELECT item_id AS id
8 , item_title AS title
9 FROM item
10 WHERE item_id BETWEEN cv_low_id AND cv_high_id;
11 item_record item%ROWTYPE;
12 BEGIN
13 OPEN c (lv_lowend, lv_highend);
14 LOOP
15 FETCH c INTO item_record;
16 EXIT WHEN c%NOTFOUND;
17 dbms_output.put_line('Title '||item_record.title||'');
18 END LOOP;
19 END;
20 /

Lines 4 through 6 define a cursor with two numeric formal parameters, cv_low_id and cv_high_id, which are also the inclusive range values of the BETWEEN operator on line 10. Line 13 opens the cursor with the lv_lowend and lv_highend call parameters.

Note that the local variables have physical sizes but the formal parameters don't. That's because formal parameters don't have physical size until runtime or, in this case, until you pass call parameters when you open the cursor on line 13.

Opening a cursor in a FOR loop is very much like opening a cursor in a simple loop. You provide a comma-delimited list of call parameters inside parentheses. The following four lines replace the six lines from the preceding example:

```
13 FOR i IN C (lv_lowend, lv_highend) LOOP
14 item := i;
15 dbms_output.put_line('Title '||item.title||'');
16 END LOOP;
```

So far you've seen how to use cursors, but there's more to see. You have the ability to use cursors inside cursors, as discussed in the next section.

## Subcursors

A nested cursor is a subcursor. You create a subcursor by embedding a correlated subquery inside the SELECT list of an explicit or dynamic cursor. Correlated subqueries include a join inside the WHERE clause that links the subquery to the outer query. You can refer to the “Correlated Subqueries” section of Appendix B for more information on correlated subqueries.

You must explicitly fetch a SELECT list into a list of variables when it includes a subcursor.

Subcursor results are assigned to variables that use a PL/SQL-only REF CURSOR data type. Then, you need to fetch their results inside a nested loop.

You may be asking yourself, “Why would I go to all that trouble?” To answer that question, let's first look at the return set of an ordinary query of three tables. The query uses inner joins to link three tables through their primary and foreign key columns (and some formatting to provide clear output).

```
SQL> COLUMN first_name FORMAT A10
SQL> COLUMN last_name FORMAT A10
SQL> COLUMN street_address FORMAT A20
SQL> COLUMN city FORMAT A8
SQL> COLUMN state FORMAT A2
SQL> COLUMN postal_code FORMAT A5
SQL> SELECT
  2    c.first_name
  3  , c.last_name
  4  , a.street_address
  5  , a.city||province AS state
  6  , a.postal_code
  7  FROM
  8    contact c INNER JOIN address a
  9  ON c.contact_id = a.contact_id INNER JOIN street_address sa
 10 WHERE c.last_name = 'Vizquel';
```

The query returns the following four rows:

| FIRST_NAME | LAST_NAME | STREET_ADDRESS | CITY | ST | ZIP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Oscar | Vizquel | 12 El Camino Real | San Jose | CA | 95192 |
| Doreen | Vizquel | 12 El Camino Real | San Jose | CA | 95192 |
| Doreen | Vizquel | 41277 Roberts Avenue | Fremont | CA | 94539 |
| Doreen | Vizquel | Apt #14 | Fremont | CA | 94539 |

The return set is symmetrical, which means you have the same number of rows for each column in the query. Let's look at Doreen Vizquel's results. There are three rows returned for Doreen Vizquel because the bottommost street_address table holds three unique results linked to the same contact row. Likewise, there are two duplicate rows returned for city, state, and zip because there are two unique street_address values linked to the same address row. This is known as a symmetrical return set, any one row is duplicated for the related unique rows.

Symmetrical return sets are normal in SQL but generally not too useful in web forms and reports. For example, suppose the program requirements call for an asymmetrical return set, like this:

## Formatted Address

```
1004 Doreen Vizquel
41277 Roberts Avenue, Apt #14
Fremont, CA, 94539

12 El Camino Real
San Jose, CA, 95192

1003 Oscar Vizquel
12 El Camino Real
San Jose, CA, 95192
```

Other than using some fancy SQL*Plus report writing commands, this type of output is not suited to a SQL SELECT statement. You can write a function that lets you return a data set like the foregoing by using subscripts.

Since the format_contact_address function returns a table collection of CLOB data types, we need to define an appropriate SQL table collection. This syntax creates the table collection of CLOBs:

```
SQL> CREATE OR REPLACE
 2  TYPE format_address_table IS TABLE OF CLOB;
 3  /
```

You now can create a function that uses subqueries to format and return a table collection of formatted contact addresses, like

```
SQL> CREATE OR REPLACE FUNCTION format_contact_address
 2  ( pv_last_name VARCHAR2 ) RETURN FORMAT_ADDRESS_TABLE IS

 4 /* Declare a reference cursor. */
 5 TYPE ref_cursor IS REF CURSOR;
 6
 7 /* Declare a nested cursor. */
 8 CURSOR all_nested_results
 9 ( cv_last_name VARCHAR2 ) IS
10 SELECT c.contact_id,
11 c.first_name,
12 || DECODE(c.middle_name,NULL, ' ', ' '||c.middle_name||' ')
13 || c.last_name AS full_name,
14 , CURSOR(SELECT a.city
15 , a.state_province AS state
16 , CURSOR(SELECT sa.street_address
17 sa.street_address
18 WHERE
19 street_address_id = a.address_id)
20 , a.postal_code
21 FROM address a
22 WHERE a.contact_id = c.contact_id
23 ORDER BY a.start_date DESC)
24 FROM contact c
25 WHERE c.last_name = cv_last_name
26 ORDER BY c.last_name,
27 c.first_name;
28
29 /* Declare a street address counter. */
30 lv_street_counter NUMBER := 0;
31 lv_index_counter NUMBER := 1;
32
33 /* Declare two reference cursors. */
34 lv_street_cursor REF_CURSOR;
35 lv_address_cursor REF_CURSOR;
36
37 /* Declare local scalar variables. */
38 lv_employee_id   NUMBER;
39 lv_full_name     VARCHAR2(62);
40 lv_city          VARCHAR2(30);
41 lv_state         VARCHAR2(2);
42 lv_street_address VARCHAR2(30);
43 lv_postal_code   VARCHAR2(10);
44
45 /* Declare a large string as the output target. */
46 lv_output_message VARCHAR2(300);
47 lv_output_table   FORMAT_ADDRESS_TABLE := format_address_table();
48
49 BEGIN
50 /* open the composite cursor. */
51 OPEN all_nested_results (pv_last_name);
52
53 /* Read through the cursor result set. */
54 LOOP
55 FETCH all_nested_results
56 INTO lv_employee_id,
57 lv_full_name,
58 lv_address_cursor;
59 EXIT WHEN all_nested_results%NOTFOUND;
60
61 /* Set message with base cursor. */
62 lv_output_message := lv_employee_id||' '||lv_full_name||CHR(10);
63
64 /* Read through the first-level nested table. */
65 LOOP
66 FETCH lv_address_cursor
67 INTO lv_city,
68 lv_state,
69 lv_street_cursor,
70 lv_postal_code;
71 EXIT WHEN lv_address_cursor%NOTFOUND;
72
73 /* Read through the second-level nested table. */
74 LOOP
75 FETCH lv_street_cursor
76 INTO lv_street_address;
77
78 /* Check for all reading all subcursor records. */
79 IF lv_street_cursor%NOTFOUND THEN
80
81 /* Append a line return at the end. */
82 IF lv_street_counter > 0 THEN
83 lv_output_message := lv_output_message||CHR(10);
84 lv_street_counter := 0;
85 END IF;
86
87 /* Append and print address, then exit subcursor. */
88
89 lv_output_message := lv_output_message||
90 || lv_city||', '||lv_state||', '
91 || lv_postal_code||CHR(10);
92 EXIT;
93 ELSE
94 /** Append street addresses. */
95 lv_street_counter := lv_street_counter + 1;
96 IF lv_street_counter = 1 THEN
97 lv_output_message := lv_output_message||
98 || lv_street_address;
99 ELSE
100 lv_output_message := lv_output_message||',' 
101 || lv_street_address;
102 END IF;
103 END IF;
104 END LOOP;
105 /** Reset message with base cursor. */
106 lv_output_message := lv_output_message||CHR(10);
107 END LOOP;
108 /** Extend space and assign to collection. */
109 lv_output_table.EXTEND;
110 lv_output_table(lv_index_counter) := lv_output_message;
111 lv_index_counter := lv_index_counter + 1;
112 END LOOP;
113 /** Close cursor resource. */
114 CLOSE all_nested_results;
115 /** Return the formatted address. */
116 RETURN lv_output_table;
117 END;
118 /
```

Line 5 declares a weakly typed system reference cursor, which is used as the target data type for the two subcursors. Lines 14 through 23 contain a subcursor that holds another subcursor. Line 22 contains the correlated subquery's join between the outer cursor and the first-level subcursor. Lines 18 and 19 (actually one line split into two to prevent wrapping in the book) contain the correlated subquery's join between the first- and second-level subcursors. Lines 34 and 35 declare two target variables for the subcursor. It's possible to eliminate the user-defined and weakly typed REF_CURSOR because Oracle provides a generic SYS_REFCURSOR data type for this exact purpose. You would change lines 34 and 35 as follows to use the built-in weakly typed cursor data type:

```
34 lv_street_cursor SYS_REFCURSOR;
35 lv_address_cursor SYS_REFCURSOR;
```
