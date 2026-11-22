```
17 BEGIN
18 /* Initialize variables. */
19 lv_rindex := dbms_application_info.set_session_longops_nohint;
20 lv_sofar := 0;
21 lv_totalwork := 9300000;
22
23 /* Set module value. */
24 dbms_application_info.set_module(
25     module_name => 'ANONYMOUS BLOCK',
26     , action_name => 'Update MONGO_ITEM.ITEM_DESC');
27
28 /* Open a cursor and fetch results. */
29 OPEN c;
30 LOOP
31     FETCH c BULK COLLECT INTO lv_rowid LIMIT 1000;
32
33     FORALL i IN 1..lv_rowid.COUNT
34         UPDATE mongo_item
35         SET item_desc = 'Ah! This is much better.'
36         WHERE rowid = lv_rowid(i);
37
38     lv_sofar := lv_sofar + 1000;
39
40     dbms_application_info.set_session_longops(
41         lv_rindex
42         , lv_slno
43         , 'updating rows'
44         , lv_obj
45         , lv_sofar
46         , lv_totalwork
47         , 'MONGO ITEM'
48         , 'rows');
49
50     EXIT WHEN c%NOTFOUND;
51     END LOOP;
52     CLOSE c; -- Release the cursor resource.
53     COMMIT;
54 END;
55
56 /
```

The set_session_longops procedure of the dbms_application_info package requires the variables from lines 4 through 8. They are input parameters and can't be omitted. We set several of these variables outside the bulk collect operation because they only need to be set once. Those set before the bulk collect are on lines 13 through 21. We also change the lv_sofar variable to properly alert the set_session_longops procedure of the dbms_application_info package. Notice that you should increase this variable at the same rate as you do the LIMIT clause.