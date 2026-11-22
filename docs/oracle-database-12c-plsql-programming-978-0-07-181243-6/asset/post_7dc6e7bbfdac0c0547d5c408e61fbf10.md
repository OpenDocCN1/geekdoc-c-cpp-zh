
/* Dynamic assignment. */
lv_raw := UTL_RAW.cast_from_number(NVL(salary, 0));

/* Convert to a RAW 64-character key. */
lv_key := UTL_RAW.cast_to_raw(lv_key_string);
lv_key := RPAD(lv_key, 64, '0');

/* Encrypt the salary before assigning it to the object type. */
lv_encrypted_data := DBMS_CRYPTO.ENCRYPT(
    lv_raw
    , dbms_crypto.ENCRYPT_AES256
    + dbms_crypto.CHAIN_CBC
    + dbms_crypto.PAD_PKCS5
    , lv_key);

self.salary := lv_encrypted_data;

RETURN;
END masked;
```

Line 30 uses the utl_raw package to cast the string into a RAW data type. Line 31 pads the key to a length of 64 digits. The padding is required for the key value when you submit it as the fifth call parameter to the dbms_crypto.encrypt function. Lines 34 through 39 demonstrate a call to the encrypt function of the dbms_crypto package.

You decrypt the value with the get_salary function by calling it with the decryption key.

While this is a trivial way to manage such an important encryption key, it's just for demonstration purposes of the dbms_crypto package. You would need to use a better approach in a real environment, but that's a topic for an advanced PL/SQL book.

The code for the function is

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1022_0.png)

```
MEMBER FUNCTION get_salary( key VARCHAR2 ) RETURN NUMBER IS
/*
 * Declare local variables for encryption. The object types hold
 * object instances and object body variables. When you place them
 * inside the methods it prevents their disclosure. */
lv_key_string    VARCHAR2(4000) := 'Encrypt Me!';
lv_decrypted_data RAW(4000);
lv_key           RAW(1000);
lv_return_value  NUMBER;

BEGIN
/* Verify key value matches local value before decrypting,
 * substitute a zero value when the key doesn't match. */
IF key = lv_key_string THEN
    lv_key := UTL_RAW.cast_to_raw(lv_key_string);
    lv_key := RPAD(lv_key, 64, '0');
    lv_decrypted_data := DBMS_CRYPTO.DECRYPT(
        self.salary
        , dbms_crypto.ENCRYPT_AES256
        + dbms_crypto.CHAIN_CBC
        + dbms_crypto.PAD_PKCS5
, lv_key);
lv_return_value := TO_NUMBER(
TO_CHAR(
UTL_RAW.cast_to_number(lv_decrypted_data)
,'99999990.00'));
ELSE
lv_return_value := 0;
END IF;
RETURN lv_return_value;
END get_salary;
```

Line 65 again pads the encryption key to a length of 64 characters before calling the decrypt function of the dbms_crypto package. That call is made on lines 66 through 71.

Once you verify that masked object type works, you need to wrap it, which obfuscates or hides the implementation details. You do that with the create_wrapped procedure of the dbms_ddl package. The syntax to wrap the logic is

```
BEGIN
dbms_ddl.create_wrapped(procedure_logic);
END;
/
```

You can test the object implementation by creating a table that uses the object type as a column data type and inserting a couple of rows of data. That code would look like this:

```
SQL> CREATE TABLE sort_demo (salary MASKED);
SQL> INSERT INTO sort_demo VALUES (masked(82000.24));
SQL> INSERT INTO sort_demo VALUES (masked(61000.12));
SQL> INSERT INTO sort_demo VALUES (masked(93000.36));
```

The following PL/SQL block tests the code:

```
SQL> DECLARE
2 o MASKED := masked(82000.12);
3 BEGIN
4 DBMS_OUTPUT.put_line ('Override: ' ||o.to_string());
5 DBMS_OUTPUT.put_line ('Decrypted: ' ||o.get_salary('Encrypt Me!'));
6 DBMS_OUTPUT.put_line ('Bad Key: ' ||o.get_salary('Incorrect'));
7 END;
8 /
```

It outputs
Override: Encrypted value
Decrypted: 82000.12
Bad Key: 0

The object type also provides sorting of the encrypted values, but that's a subject for Chapter 6. Download and test the code if you're curious.

## DBMS_FGA

Setting up fine-grain auditing (FGA) is one of the easier methods available in Oracle's built-in library. To do so, you use the Oracle built-in package dbms_fga to create audit policies, as demonstrated in the next example.

This block executes the DBMS_FGA.ADD_POLICY procedure:

```
SQL> BEGIN
   2  DBMS_FGA.ADD_POLICY(
   3     object_schema       => 'VIDEO',
   4     object_name         => 'PRICE',
   5     policy_name         => 'AUDIT_PRICE_MODXML',
   6     audit_condition     => 'VIDEO_STORE.PRICE.AMOUNT < 1',
   7     audit_column        => 'AMOUNT',
   8     handler_schema      => NULL,
   9     handler_module      => NULL,
  10     enable              => TRUE,
  11     statement_types     => 'INSERT, UPDATE',
  12     audit_trail         => DBMS_FGA.XML + DBMS_FGA.EXTENDED
  13    , audit_column_opts  => DBMS_FGA.ANY_COLUMNS );
  14  END;
  15  /
```

Observe that the entire setup spans only 15 lines of code. This is much easier than coding audit triggers. Oracle automatically logs an update of the video.price table in the data dictionary:

```
SQL> UPDATE video.price
   2  SET amount = .25
   3  WHERE active_flag = 'Y'
   4  AND rownum <= 5;
```

The update is recorded even if you issue a ROLLBACK:

```
SQL> ROLLBACK;
```

If you issue the following query, using an account with rights to the V$XML_AUDIT_TRAIL view, you can see the results of the audit:

```
SQL> SELECT os_user
   2  , os_host
   3  , object_schema
   4  , object_name
   5  , policy_name
   6  , sql_bind
   7  , sql_text
   8  FROM v$xml_audit_trail;
```

It produces the following output (which has been manually wrapped):

| OS_USER | OS_HOST | OBJECT_SCHEMA | OBJECT_NAME | POLICY_NAME | SQL_BIND | SQL_TEXT |
|---|---|---|---|---|---|---|
| harperjm | WORKGROUP\\HARPERJM-PC | VIDEO_STORE | PRICE | AUDIT_PRICE_MODXML | (null) | UPDATE video_store.price SET amount = .25 ... |

Notice that the audit policy captures user information and the SQL statement that violated your audit condition. Also, observe that you insert only one row, instead of many rows, for each record affected.

## Case Study: Query Tool

This section shows a simple example of how you can combine built-in packages to create workable programs that benefit your organization. John Harper actually used this program to measure the runtime and statistics for business-critical reports. His IT department created service-level agreements with their business line-units that defined maximum runtimes for their ten most important queries, and we needed a way to track each query.

I've stripped out sections from the original program to keep the example short; a complete solution includes additional instrumentation, alerting, and log cleanup. All of these were completed in our actual package by using Oracle built-in functions.

We gave the following grants to the VIDEO PDB user:

```
SQL> GRANT SELECT ON v_$statname TO video;
SQL> GRANT SELECT ON v_$mystat TO video;
SQL> GRANT SELECT ON v_$session TO video;
SQL> GRANT CREATE VIEW TO video;
```

We were required to grant these rights in order to create the rts_session_stats view shown next. We also created the following table to hold a roster of queries that we wanted to measure. This table acts like a driver to our measuring program:

```
SQL> CREATE TABLE rts_query
2 ( report_id INTEGER
3 , report_name VARCHAR2(50)
4 , report_description VARCHAR2(150)
5 , view_name VARCHAR2(65)
6 , interval_text VARCHAR2(30)
7 , end_time TIMESTAMP
8 , max_duration INTERVAL DAY(3) TO SECOND(2)
9 , ia_active_of_flag INTEGER );
```

We inserted rows into this table with this syntax:

```
SQL> INSERT INTO rts_query
2 VALUES
3 (
4 'SALES_RIF_MONTHLY_GT_2012'
5 ,'The gross total of rental revenue per month in 2012'
6 ,'sales_rif_monthly_gt_2012'
7 ,'FREQ=HOURLY;INTERVAL=3'
8 ,SYSDATE + 5
9 ,'0 0:20:0.0'
10 ,1);
```

Observe the view_name field in the foregoing INSERT statement. The dbms_scheduler package's create_job procedure has a job_action parameter that is limited to 4,000 bytes. This column lets you push either a SQL statement or a PL/SQL block into the procedure. The physical limit on the parameter isn't a big deal for standard reports, but some data warehousing queries exceed it. We actually found that about 60 percent of our data warehousing queries exceeded the 4,000-byte limit.

We create views to represent the underlying query, which ensures we fit within the 4,000-byte limit. Then, we simply reference the view, like so:

```
SQL> CREATE OR REPLACE VIEW sales_rif_monthly_gt_2012 AS
  2  SELECT TO_CHAR(rental_date, 'MON-YYYY') AS month_year
  3        , SUM(rental_price) AS monthly_gt
  4  FROM   rental_item_fact
  5  WHERE  rental_date BETWEEN '01-Jan-2012' AND '31-Dec-2012'
  6  GROUP  BY TO_CHAR(rental_date, 'MON-YYYY')
  7  ORDER  BY TO_DATE(month_year, 'MON-YYYY');
```

This view was built on a fictitious table named rental_item_fact. We populate that table with 20,000,000 rows to make our Oracle database server work a bit harder. This task was easy because we used the built-in dbms_random package to generate realistic data. However, you may need to drop the rental_item_fact table first:

```
SQL> DROP TABLE rental_item_fact CASCADE CONSTRAINTS PURGE;

SQL> CREATE TABLE rental_item_fact
  2  ( contact_id    INTEGER
  3  , rental_id     INTEGER
  4  , rental_item_id INTEGER
  5  , rental_type_id INTEGER
  6  , rental_date   DATE
  7  , rental_price  NUMBER);
```

Having created the table, we use the MERGE statement to insert or update data:

```
SQL> MERGE
  2  INTO    rental_item_fact rif
  3  USING   (WITH iterator AS
  4           (SELECT ROUND(dbms_random.value(1001,1007)) AS contact_id
  5                    , ROUND(dbms_random.value(1001,1093)) AS item_id
  6                    , ROUND(dbms_random.value(1037,1039)) AS price_type
  7                    , TRUNC(SYSDATE - dbms_random.value(1,1095)) AS rental_date
  8                    , level AS rental_item_id
  9                    , 1
 10           FROM   dual
 11           CONNECT BY LEVEL <= 20000000)
 12  SELECT  i.contact_id AS contact_id
 13         , i.item_id AS item_id
 14         , i.rental_id AS rental_id
 15         , i.price_type AS rental_item_type_id
 16         , i.rental_date AS rental_item_date
 17         , i.amount AS rental_amount
 18         , p.price
 FROM price p INNER JOIN iterator i
```
