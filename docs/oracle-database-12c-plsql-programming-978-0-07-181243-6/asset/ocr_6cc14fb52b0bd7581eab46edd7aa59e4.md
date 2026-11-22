The casting issue works the same way because POSITION (1:3) expects to find a fixed-length string. The value in the flat file can be cast successfully only when it is a number. The grocery table reads values from a flat file, like this:

```
1 Apple 1.49
2 Orange 2
```

These are the preferred solutions when importing large amounts of data. Many data imports include values that belong in multiple tables. Import sources that include data for multiple tables are composite import files. Most import source files generally ignore or exclude surrogate key values because they'll change in the new database. Importing the data is important, but taking data from the externally managed table into the normalized business model can be tricky. The MERGE statement lets you import data, and, based on some logic, you can determine whether it's new or existing information. The MERGE statement then lets you insert new information or update rows of existing data.

# Oracle Data Pump Files

Oracle Data Pump lets you read and write data in a proprietary format. It is most often used for backup and recovery. You have import files for reading proprietary formatted files and export tables for saving data in a proprietary format. The next example requires you to create a new download virtual directory and grant the directory read and write permissions. The following creates a table that exports data to an Oracle Data Pump-formatted file:

```
SQL> CREATE TABLE item_export
2 ORGANIZATION EXTERNAL
3 ( TYPE oracle_datapump
4 DEFAULT DIRECTORY download
5 LOCATION ('item_export.dmp')
6 ) AS
7 SELECT item_id
8 item_barcode
9 , item_type
10 , item_title
11 , item_subtitle
12 , item_rating
13 , item_rating_agency
14 , item_release_date
15 , created_by
16 , creation_date
17 , last_updated_by
18 , last_update_date
19 FROM item;
```

The exporting process with externally organized tables has only one very noticeable problem, which is that it throws a nasty error when the file already exists, like so:

```
CREATE TABLE item_export
*
ERROR at line 1:
ORA-29913: error in executing ODCIEXTTABLEOPEN callout
ORA-29400: data cartridge error
KUP-11012: file item_export.dmp IN C:\DATA\Download already EXISTS
```