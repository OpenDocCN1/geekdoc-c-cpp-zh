You can find that physical system directory (or canonical path) by writing the following query as the system user:

```
SQL> SELECT *
  2  FROM   dba_directories
  3  WHERE  directory_name = 'IMAGES';
```

After you've configured the virtual directory and put the Raiders3.png file in the correct directory, you should insert a BFILE locator into a database column for testing. You can use the following statement to update a column with a BFILE locator:

```
SQL> UPDATE item
  2  SET    item_photo = BFILENAME('IMAGES', 'Raiders3.png')
  3  WHERE  item_id = 1055;
```

You need to commit the update as follows. If you forget that step, later you may get a browser error telling you the image can't be displayed because it contains errors. This is the standard error when the BFILE column returns a null or empty stream.

```
SQL> COMMIT;
```

You can verify that the file exists and the virtual directory resolves. Confirming the existence of the file before attempting to open it provides your program with more control. The following anonymous block lets you confirm the file existence and get its file size. Naturally, you must enable SERVEROUTPUT in SQL*Plus to see any output.

```
SQL> DECLARE
  2    file_locator BFILE;
  3    BEGIN
  4    SELECT item_photo INTO file_locator FROM item WHERE item_id = 1055;
  5    /* Check for a valid locator. */
  6    IF dbms_lob.fileexists(file_locator) = 1 THEN
  7      dbms_output.put_line(
  8        'File is: ['||dbms_lob.getlength(file_locator)||']');
  9    ELSE
 10      dbms_output.put_line('No file found.');
 11    END IF;
 12  END;
 13  /
```

The dbms_lob.fileexists function was built to work in both SQL and PL/SQL. Since SQL does not support a native Boolean data type, the function returns a 1 when it finds a file and a 0 when it fails. The anonymous block should return the following:

```
File is: [126860]
```

If you've successfully added both the image alias and the virtual directory to your Apache httpd.conf file, you should be able to display the file by using the following URL:

```
http://<hostname>.<domain_name>/images/Raiders3.png
```

Figure 10-5 depicts the image file found by the URL by itself.