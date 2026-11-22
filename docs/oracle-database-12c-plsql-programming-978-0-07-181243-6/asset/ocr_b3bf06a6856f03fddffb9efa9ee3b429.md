Watching the progress of your query is easy. Just run the following query:

```
SQL> SELECT opname
2 , target_desc
3 , sofar
4 , totalwork
5 , elapsed_seconds
6 , message
7 FROM v$session_longops
8 WHERE target_desc = 'MONGO_ITEM';
```

It displays the following results:

| OPNAME | TARGET_DESC | SOFAR | TOTALWORK | ELAPSED_SECONDS |
|---|---|---|---|---|
| updating rows | MONGO_ITEM | 9226000 | 9300000 | 551 |

The message portion of the results would wrap given the formatting of the book, so it's shown next on its own line:

```
MESSAGE
updating rows: MONGO_ITEM 4173473632: 9226000 out of 9300000 rows done
```

Change the size of the LIMIT clause to determine the amount of work fetched per cycle. In this case, I tried several values, ranging from hundreds to tens of thousands, and found that very large and small sizes can be problematic. Also, notice in Figure D-2 that CPU usage is much more predictable.

I've provided this example not only to show how to use set_session_longops procedure of the dbms_application_info package but also to reiterate that a simple MERGE or CTAS will greatly outperform bulk collect methods. Moreover, I wish to restate that performing updates of this fashion serially (row by row) with commits inside the loop is just bad practice.

On the other hand, the following SQL statement completes the entire operation in 6.82 seconds:

```
SQL> CREATE TABLE new_mongo_item AS
2 SELECT item_id
3 , item_barcode
4 , item_title
5 , item_subtitle
6 , 'This is the fastest method yet.' item_desc
7 FROM mongo_item;
```

Once completed, you merely need to issue a set of rename and drop commands, and your new mongo_item table is fully modified. What's more, the 6.82-second update happens to a secondary table, which does not affect online queries. Lastly, notice the overall CPU usage, as shown in Figure D-3.