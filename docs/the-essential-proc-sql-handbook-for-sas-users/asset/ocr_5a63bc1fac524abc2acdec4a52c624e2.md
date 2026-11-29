If the width of a column containing character data is changed to a smaller value, then the values stored in that column in the table are truncated. If the width of the column is increased, blanks are added to character values stored in that column to expand the current values to the new length.

Columns of numeric data type, however, behave differently. Although an ALTER statement can be issued changing the width or number of decimal places, the storage space is changed. Numeric values are always stored with the maximum available precision and a length of 8 bytes unless a LENGTH modifier is specified at the time of table creation. Precision can be lost if inadequate storage space is allocated to the column.

In the second example following the Bluesky Publishing client table is altered to reduce the length of the phone column from 25 to 10. The clientno column, specified as a numeric data type, is also altered to reduce its width to 3. For reference, see the first example following. Here the table description and the table contents are provided before the table is altered.

```
```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

DESCRIBE TABLE BLUESKY.CLIENT;
SELECT clientno, phone
FROM bluesky.client;
```
```

# SAS log:

```
```
NOTE: SQL table BLUESKY.CLIENT was created like:

create table BLUESKY.CLIENT( bufsize=8192 )
(
   CLIENTNO  num,
   COMPANY   char(25),
   CONT_FST  char(10),
   CONT_LST  char(15),
   DEPT      char(25),
   PHONE     char(25),
   FAX       char(25)
);
```
```