```
22 PRAGMA EXCEPTION_INIT(invalid_view_name, -20001);
23
24 /* Declare a dynamic cursor. */
25 CURSOR c(cv_view_name VARCHAR2) IS
26 SELECT text
27 FROM user_views
28 WHERE view_name = cv_view_name;
29
30 FUNCTION verify_view_name
31 (pv_view_name VARCHAR2 )
32 RETURN BOOLEAN AS
33 /* Default return value. */
34 lv_return_result BOOLEAN := FALSE;
35
36 /* Declare cursor to check view name. */
37 CURSOR c(cv_view_name VARCHAR2) IS
38 SELECT NULL
39 FROM user_views
40 WHERE view_name = cv_view_name;
41
42 BEGIN
43 FOR i IN c(pv_view_name) LOOP
44 lv_return_result := TRUE;
45 END LOOP;
46
47 RETURN lv_return_result;
48 END verify_view_name;
49
50 BEGIN
51 /* Throw exception when invalid view name. */
52 IF NOT verify_view_name(pv_view_name) THEN
53 RAISE invalid_view_name;
54 END IF;
55
56 /* Open, fetch, and close cursor to capture view text. */
57 OPEN c(pv_view_name);
58 FETCH c INTO lv_long_view; -- Fetched into a LONG variable.
59 CLOSE c;
60
61 /* Create dynamic statement. */
62 lv_stmt := 'SELECT text' || CHR(10)
63 || 'FROM user_view' || CHR(10)
64 || 'WHERE view_name = '''||pv_view_name||''';';
65
66 /* Parse and define a LONG column. */
67 dbms_sql.parse(lv_cursor, lv_stmt, dbms_sql.native);
68 dbms_sql.define_column_long(lv_cursor.l);
69
70 /* Only attempt to process the return value when fetched. */
71 IF dbms_sql.execute_and_fetch(lv_cursor) = 1 THEN
72 dbms_sql.column_value_long(
73 lv_cursor
74 , LENGTH(lv_long_view) -- Size a LONG variable.
75 , lv_string -- Output the VARCHAR2 string.
```