The RESULT_CACHE clause instructs the PL/SQL engine to check the result cache for function calls with matching actual parameters. A matching function call also stores the result, and the cache returns the result and skips rerunning the function. This means the function only runs when new parameters are sent to it.

![](bbox=[0.053, 0.193, 0.116, 0.228])

NOTE Cross-session functions only work with IN mode formal parameters.

The prototype for the RESULT_CACHE clause has an optional RELIES_ON clause. The RELIES_ON clause is critical because it ensures any change to the underlying result set invalidates the result cache. This also means any DML transactions that would change result sets. The RELIES_ON clause ensures that the cache is dynamic, representing the current result set. You can list any number of dependent tables in the RELIES_ON clause, and they're listed as comma-delimited names.

The next example depends on the downloadable code from the publisher's website. You can find a description of the code in the Introduction. Also, this example builds upon the discussion of table collections in Chapter 6.

This statement lets you build a collection of VARCHAR2 values:

![](bbox=[0.053, 0.483, 0.116, 0.528])

```
SQL> CREATE OR REPLACE
2   TYPE strings AS TABLE OF VARCHAR2(60);
3  /
```

This function implements a cross-session result cache with the RELIES_ON clause:

![](bbox=[0.053, 0.553, 0.116, 0.583])

```
SQL> CREATE OR REPLACE FUNCTION get_title
2   ( pv_partial_title VARCHAR2 ) RETURN STRINGS
3   RESULT_CACHE RELIES_ON( item ) IS
4   /* Declare control and collection variable. */
5   counter NUMBER := 1;
6   return_value STRINGS := strings();
7
8   -- Define a parameterized cursor.
9   CURSOR get_title
10   ( cv_partial_title VARCHAR2 ) IS
11   SELECT item_title
12   FROM item
13   WHERE UPPER(item_title) LIKE '%'||UPPER(cv_partial_title)||'%';
14   BEGIN
15   -- Read the data and write it to the collection in a cursor FOR loop.
16   FOR i IN get_title(pv_partial_title) LOOP
17   return_value.EXTEND;
18   return_value(counter) := i.item_title;
19   counter := counter + 1;
20   END LOOP;
21   RETURN return_value;
22   END get_title;
23  /
```