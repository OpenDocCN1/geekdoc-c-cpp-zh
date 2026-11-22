
## Pipelined Results Are Limited to SQL Scope

There is a temptation to pass the return value from a pipelined function to another PL/SQL module because it isn't clear that these aggregate tables are designed only for use in SQL statements. You receive a PLS-00653 error when you try to pass a pipelined function result to another PL/SQL program as an allowed parameter. A PLS-00653 error states that "aggregate/table functions are not allowed in PL/SQL scope." Pipelined table results are only accessible in SQL scope.

The following procedure passes compilation checks because it refers to a valid PL/SQL collection type:

```sql
CREATE OR REPLACE PROCEDURE read_pipe
( pipe_in pipelined.account_collection ) IS
BEGIN
  FOR i IN 1 .. pipe_in.LAST LOOP
    dbms_output.put (pipe_in(i).account);
    dbms_output.put (pipe_in(i).full_name);
  END LOOP;
END read_pipe;
/
```

This seems a logical segue to control the reading of a pipelined table. The following demonstrates how you would call the procedure by passing the result set of a call to the pipelined pf function:

```sql
EXECUTE read_pipe(pf);
```

This raises the following error message:

```sql
BEGIN read_pipe(pf); END;
  *
ERROR at line 1:
ORA-06550: line 1, column 10:
PLS-00653: aggregate/table functions are not allowed in PL/SQL scope
```

The error occurs because the actual data type passed to the procedure is a pipelined aggregate or table with equivalent values but not a PL/SQL collection data type. Fortunately, the error message gives you great feedback when you know that a pipelined aggregate table isn't a PL/SQL collection type.

Line 6 refers to the local lv_list associative array, which is based on an associative array type defined in the type_defs package example. Oracle Database 12c knows how to translate the associative array in the context between PL/SQL and SQL because lv_list is declared in the local block where you call the SELECT statement.

You now know how to use pipelined functions and understand their strengths and weaknesses. They're great tools when you want to get data into a query or view that requires procedural logic.

## Object Table Functions

Although no clause exists for object table functions, it seems best to discuss them here because they are the new alternative to pipelined table functions. They let you convert SQL collections to a SQL result set. This eliminates the need for using PL/SQL associative arrays in all but a few rare cases. One of those would be when you want a sparsely populated string-based index.

As a rule, SQL table collections perform as well as associative arrays. They also are more flexible to work with when you call them from external languages, like Java.

Creating an object table function is a three-step process: you define the record structure as an object type, then define the collection, and finally define a function to show how to return the collection from a PL/SQL context to a SQL context.

Ultimately, you can simply query the models inside a SQL statement. This makes lists and arrays of SQL object types reusable in the context of external programming languages such as C#, C++, Java, and Hypertext Preprocessor (PHP).

You create the base SQL user-defined type (UDT) like this:

```sql
CREATE OR REPLACE TYPE title_structure IS OBJECT
( title varchar2(60)
, subtitle varchar2(60) );
/
```

You can create the collection by using a varray or table collection. A table collection is always the more flexible option because it doesn’t have a predefined number of elements. You create a SQL table collection of the object type like this:

```sql
CREATE OR REPLACE
TYPE title_table IS TABLE OF title_structure;
/
```

The following function is a rather trivial example but is effective because of its readability and small size (it has one less input parameter than the earlier anonymous block). Naturally, when you write real logic, it will be a bit more complex, because this could easily be solved as an ordinary query:

```sql
CREATE OR REPLACE FUNCTION get_full_titles
( pv_title  VARCHAR2 ) RETURN TITLE_TABLE IS

-- Declare a variable that uses the record structure.
lv_counter   PLS_INTEGER := 1;

-- Declare a variable that uses the record structure.
lv_title_table  TITLE_TABLE := title_table();

-- Declare dynamic cursor structure.
CURSOR c   ( cv_search VARCHAR2 ) IS
SELECT   item_title, item_subtitle
FROM     item
WHERE    REGEXP_LIKE( item_title
                      , '^'||cv_search||'.*','i')
AND      item_type =
         (SELECT   common_lookup_id
          FROM     common_lookup
          WHERE common_lookup_type =
          'DVD_WIDE_SCREEN')
ORDER BY release_date;

BEGIN
-- Open the cursor and map results to collection.
FOR i IN C (pv_title) LOOP
  lv_title_table.EXTEND; -- Extends memory.

  /* The assignment pattern for a SQL Collection is
  incompatible with the cursor row type, and you
  must construct an instance of the object type
  before assigning it to collection. */
  lv_title_table(lv_counter) :=
  title_structure(i.item_title, i.item_subtitle);
  lv_counter := lv_counter + 1; -- Increment counter.
END LOOP;
RETURN lv_title_table;
END;
/
```

Line 8 declares the collection variable by instantiating it as a null value collection. Inside the FOR loop, line 26 extends memory space for a new element in the collection. Lines 32 and 33 assign an instance of the title structure to an indexed element of the collection. It is critical that you note that the assignment requires that you explicitly construct an instance of the structure by passing actual parameters of equal type.

You can then query the result as follows:

```sql
SELECT title
FROM TABLE(get_full_titles('Harry'));
```

The column name is no longer that of the table but is that of the element in the SQL record structure. This differs from the column_value pseudocolumn returned by an Attribute Data Type (ADT) collection, as qualified in Chapter 6. It does not appear after all that they put the Harry Potter movies into moratorium after all. The results from the query are

| TITLE |
| :--- |
| Harry Potter and the Sorcerer's Stone |
| Harry Potter and the Chamber of Secrets |
| ... |

Composite variables are tremendously valuable assets in the PL/SQL and SQL programming environment. They let you define complex logic in named blocks that you can then simply query in C#, Java, or PHP programs. You should take advantage of composite variables where possible.

## RESULT_CACHE Clause

The RESULT_CACHE clause was new in Oracle Database 11g. Oracle Database 12c extends the behaviors of result cache functions to work with invoker rights programs. A result cache function stores the function name, the call parameters, the results, and the CURRENT_USER value in the SGA. Oracle Database 12c adds the CURRENT_USER value to the stored results. This is how Oracle Database 12c maintains different result sets for different callers of the same function.

The RESULT_CACHE clause instructs the PL/SQL engine to check the result cache for function calls with matching actual parameters. A matching function call also stores the result, and the cache returns the result and skips rerunning the function. This means the function only runs when new parameters are sent to it.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_354_0.png)

NOTE Cross-session functions only work with IN mode formal parameters.

The prototype for the RESULT_CACHE clause has an optional RELIES_ON clause. The RELIES_ON clause is critical because it ensures any change to the underlying result set invalidates the result cache. This also means any DML transactions that would change result sets. The RELIES_ON clause ensures that the cache is dynamic, representing the current result set. You can list any number of dependent tables in the RELIES_ON clause, and they're listed as comma-delimited names.

The next example depends on the downloadable code from the publisher's website. You can find a description of the code in the Introduction. Also, this example builds upon the discussion of table collections in Chapter 6.

This statement lets you build a collection of VARCHAR2 values:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_354_1.png)

```sql
CREATE OR REPLACE
TYPE strings AS TABLE OF VARCHAR2(60);
/
```

This function implements a cross-session result cache with the RELIES_ON clause:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_354_2.png)

```sql
CREATE OR REPLACE FUNCTION get_title
( pv_partial_title VARCHAR2 ) RETURN STRINGS
RESULT_CACHE RELIES_ON( item ) IS
/* Declare control and collection variable. */
counter NUMBER := 1;
return_value STRINGS := strings();

-- Define a parameterized cursor.
CURSOR get_title
( cv_partial_title VARCHAR2 ) IS
SELECT item_title
FROM item
WHERE UPPER(item_title) LIKE '%'||UPPER(cv_partial_title)||'%';
BEGIN
-- Read the data and write it to the collection in a cursor FOR loop.
FOR i IN get_title(pv_partial_title) LOOP
  return_value.EXTEND;
  return_value(counter) := i.item_title;
  counter := counter + 1;
END LOOP;
RETURN return_value;
END get_title;
/
```
