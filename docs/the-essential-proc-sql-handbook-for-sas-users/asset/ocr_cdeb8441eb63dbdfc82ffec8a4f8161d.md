# SAS log:

```
NOTE: SQL table BLUESKY.CLIENT was created like:

create table BLUESKY.CLIENT( bufsize=8192 )
  (
    CLIENTNO num,
    COMPANY  char(25),
    CONT_FST char(10),
    CONT_LST char(15),
    DEPT     char(25),
    PHONE    char(10),
    FAX      char(25)
  );
```

# SAS output:

| clientNo | phone |
|---|---|
| 1001 | 512-495-43 |
| 2010 | 312-756-78 |
| 3007 | 01223-5685 |
| 4008 | 874-2339 |
| 5005 | 61-8-8303- |
| 6090 | 49-30-8252 |
| 7008 | 33-14-362- |
| 8003 | 604-261-36 |

**Tip:** By default, numeric variables are assigned a length of 8 bytes allowing for maximum precision with 16-decimal digits. Reducing the length of a numeric column reduces its storage space, which in turn may adversely affect the precision of the data values within the column.

In the next example an attempt is made to return the phone column width to its original size. Although the DESCRIBE statement output confirms that the phone column is now 25 characters in length, the phone numbers in the column remain at the truncated length of 10 characters.