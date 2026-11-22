```
10  CURSOR c IS
11  SELECT cl.common_lookup_id AS lookup_id
12  , SUBSTR(cl.common_lookup_meaning,1,60) AS lookup_meaning
13  FROM common_lookup cl
14  WHERE cl.common_lookup_table = 'ITEM'
15  AND cl.common_lookup_column = 'ITEM_TYPE'
16  AND SYSDATE BETWEEN
17  cl.start_date AND NVL(cl.end_date,TRUNC(SYSDATE) + 1)
18  ORDER BY cl.common_lookup_meaning;
19
20 BEGIN
21
22 FOR i IN C LOOP
23 lv_lookup_table.EXTEND;
24
25 /* The assignment pattern for a SQL collection is
26 incompatible with the cursor return type, and you
27 must construct an instance of the object type before
28 assigning it to a collection. */
29 lv_lookup_table(lv_counter) := item_structure( i.lookup_id
30 , i.lookup_meaning
31 , user );
32
33 lv_counter := lv_counter + 1;
34
35 END LOOP;
36
37 /* Call an autonomous procedure to log the queried values. */
38 log_item_lookup(lv_lookup_table);
39
40 RETURN lv_lookup_table;
41 END;
/
```

A best practice is to use a SQL collection UDT when you want to store the value set in a table, which is what the call to log_item_lookup on line 36 does. You could use a PL/SQL UDT, but then you'd require a CAST operation inside the anonymous procedure.

```
SQL> CREATE OR REPLACE VIEW item_lookup_view AS
2 SELECT *
3 FROM TABLE(get_item_types);
```

Lastly, we can use the following query to confirm that our embedded procedure works after we query the view:

```
SQL> SELECT looked_up_id
2 , log.id
3 , log.lookup
4 FROM item_lookup_up ilu CROSS JOIN TABLE(ilu.looked_up) log;
```