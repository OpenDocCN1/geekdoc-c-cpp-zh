```
20 ON i.item_id = p.item_id
21 AND i.price_type = p.price_type
22 WHERE p.active_flag = 'Y') a
23 ON (rif.contact_id = a.contact_id AND
24 rif.rental_item_id = a.rental_item_id AND
25 rif.rental_item_type = a.rental_item_id AND
26 rif.rental_item_id = a.rental_item_id AND
27 rif.rental_type_id = a.rental_item_type_id)
28 WHEN NOT MATCHED THEN
29 INSERT
30 VALUES
31 ( a.contact_id
32 , a.item_id
33 , a.rental_id
34 , a.rental_item_id
35 , a.rental_item_type_id
36 , a.rental_date
37 , a.rental_amount);
```

The previous MERGE statement completed the 20,000,000-row insert in about 3 minutes. We find that merging is very fast and oftentimes preferred over procedural methods. The effectiveness of a MERGE statement increases when the table is highly parallelized.

Our last bit of setup before creating our logging package requires the creation of two tables and one view. The view is important because it exposes Oracle's automatic statistics gathering to our tool:

```
SQL> CREATE OR REPLACE FORCE VIEW VIDEO.RTS_SESSION_STATS AS
2 SELECT SYS_CONTEXT('USERENV','SID') sid
3 , 'STAT' stat_type
4 , name stat_name
5 , value stat_value
6 FROM v$statname a
7 , v$mystat m
8 WHERE a.statistic# = m.statistic#
9 UNION ALL
10 SELECT SYS_CONTEXT('USERENV','SID') sid
11 , 'LATCH' stat_type
12 , l.name stat_name
13 , l.gets stat_value
14 FROM v$latch l
15 UNION ALL
16 SELECT SYS_CONTEXT('USERENV','SID') sid
17 , 'TIME' stat_type
18 , 'Wall time' stat_name
19 , TO_NUMBER(TO_CHAR(systimestamp,'DDMMYYYYHHMISS.FF9')) stat_value
20 FROM dual;
```

You can create a real-time statistics table with the following:

```
SQL> CREATE TABLE rts_stats_history
2 ( report_id INTEGER
3 , job_name VARCHAR2(30)
4 , sid INTEGER
5 , stat_type VARCHAR2(5)
6 , stat_name VARCHAR2(100)
7 , stat_value NUMBER
8 , runtime TIMESTAMP);
```