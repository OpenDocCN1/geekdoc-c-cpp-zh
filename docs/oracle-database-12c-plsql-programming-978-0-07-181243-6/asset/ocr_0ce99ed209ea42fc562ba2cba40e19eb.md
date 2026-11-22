```
13    , table_name        => 'ITEM';
14    , column_name       => 'ITEM_BLOB';
15    , primary_key_name  => 'ITEM_ID'
16    , primary_key_value => TO_CHAR(i.item_id) );
17  END LOOP;
18
19  END;
/
```

The call to the load_blob_from_file procedure is made for every item_id value that meets the business rule, which is defined by the regular expression search. The regular expression gets all DVD and VHS rows where the item_title is “Harry Potter and the Sorcerer’s Stone” and the apostrophe is back-quoted to treat the embedded single quote as an embedded apostrophe. The item_type maps to a string value starting with a DVD or VHS substring, which means that images are loaded into all the target columns for any matching rows. Appendix E explains further how regular expressions work in Oracle Database 12c.

You can run the following formatting and query to confirm that the two rows now have BLOB columns with binary data streams.

```
SQL> -- Format column for output.
SQL> COL item_id      FORMAT 9999
SQL> COL item_title   FORMAT A50
SQL> COL size         FORMAT 9,999,990
SQL> -- Query column size.
SQL> SELECT item_id
   2  ,      item_title
   3  ,      dbms_lob.getlength(item_blob) AS "SIZE"
   4  FROM   item
   5  WHERE  dbms_lob.getlength(item_blob) > 0;
```

It yields the following three rows:

| ITEM_ID | ITEM_TITLE | SIZE |
|---|---|---|
| 1021 | Harry Potter and the Sorcerer's Stone | 121,624 |
| 1022 | Harry Potter and the Sorcerer's Stone | 121,624 |

This section has shown you how to load directly from files into BLOB columns. You have also revisited how to use the dbms_lob package to read external files. You should note that there is less security restriction than that required to perform utl_file or external Java file I/O operations.

# Working with LOBs Through Web Pages

Like PL/SQL, external programming languages work with the same limitations for uploading and writing CLOB or NCLOB columns. You must choose whether you enter small chunks (32,767 bytes) or large chunks of 1MB or beyond. This section assumes you want to upload and write large chunks.

The PHP solution is a bit easier than deploying EJBs (Enterprise JavaBeans) because it has fewer noticeably moving parts. You should note that this type of solution builds a PL/SQL procedure that can support any external web programming language that works with the Oracle JDBC or OCI8 libraries.