

The overloaded procedure has the following prototypes:

```
FRAGMENT_INSERT(lob_loc => blob_locator
,amount => amount
,offset => offset
,buffer => raw_buffer)
FRAGMENT_INSERT(lob_loc => clob_locator
,amount => amount
,offset => offset
,buffer => character_buffer)
```

## FRAGMENT_MOVE 过程

You call the fragment_move procedure to move a chunk of data (or a stream) to another location in the same LOB. This function only works with BLOB, CLOB, or NCLOB data types. The fragment_move procedure is a pass-by-reference procedure for the LOB locator parameter.

The overloaded procedure has the following prototypes:

```
FRAGMENT_MOVE(lob_loc => blob_locator
,amount => amount
,src_offset => source_offset
,dest_offset => destination_offset)
FRAGMENT_MOVE(lob_loc => clob_locator
,amount => amount
,src_offset => source_offset
,dest_offset => destination_offset)
```

## FRAGMENT_REPLACE 过程

You call the fragment_replace procedure to move a chunk of data (or a stream) to replace a chunk of data in the same LOB. This function only works with BLOB, CLOB, or NCLOB data types. The fragment_replace procedure is a pass-by-reference procedure for the LOB locator parameter.

The overloaded procedure has the following prototypes:

```
FRAGMENT_REPLACE(lob_loc => blob_locator
,old_amount => old_amount
,new_amount => new_amount
,offset => offset
,buffer => buffer)
FRAGMENT_REPLACE(lob_loc => clob_locator
,old_amount => old_amount
,new_amount => new_amount
,offset => offset
,buffer => buffer)
```

## ISSECUREFILE 函数

You call the issecurefile function in Oracle Database 11g or newer to determine if a BLOB, CLOB, or NCLOB is configured as a secure file. This function only works in a PL/SQL scope because it returns a BOOLEAN data type, and it is a pass-by-value function.

The overloaded function has the following prototypes:

```
ISSECUREFILE(lob_loc => blob_locator) RETURNS BOOLEAN
ISSECUREFILE(lob_loc => clob_locator) RETURNS BOOLEAN
```

The following anonymous block demonstrates how to use this new function:

```
SQL> DECLARE
 2   audit_blob BLOB;
 3   CURSOR c IS
 4   SELECT NVL(item_blob,empty_blob())
 5   FROM item
 6   WHERE item_id = 1021;
 7  BEGIN
 8   OPEN c;
 9   FETCH c INTO audit_blob;
10  IF dbms_lob.issecurefile(audit_blob) THEN
11   dbms_output.put_line('A secure file.');
12  ELSE
13   dbms_output.put_line('Not a secure file.');
14  END IF;
15  CLOSE c;
16  END;
17  /
```

The issecurefile function requires that the BLOB column be initialized. If you attempt to apply this function to an invalid LOB locator, it raises an ORA-22275 error. There is an opportunity to find this error anytime a row leaves the BLOB column non-initialized or null. It is a good coding practice to enclose it in an NVL function call providing an empty_blob or empty_clob constructor. By so doing, you evaluate for SecureFiles without the risk of raising a null exception. This approach ensures both nonsecure files and null values are managed by the ELSE clause. The approach also lets you suppress runtime errors triggered by an invalid LOB locator exception.

## LOADBLOBFROMFILE 过程

You call the loadblobfromfile procedure to copy a physical file, treated as a BFILE, to a BLOB data type. The loadblobfromfile procedure is a pass-by-reference procedure for the destination LOB locator and the destination and source offset parameters. You must always call the open procedure before this file, or you will raise an ORA-22889 for an unopened file.

The procedure has the following prototype:

```
LOADBLOBFROMFILE(dest_lob => destination_blob_locator
                     ,src_bfile => source_bfile
                     ,amount => amount
                     ,dest_offset => destination_offset
                     ,src_offset => source_offset)
```

## LOADCLOBFROMFILE 过程

You call the loadclobfromfile procedure to copy a physical file, treated as a BFILE, to a CLOB data type. The loadclobfromfile procedure is a pass-by-reference procedure for the destination LOB locator, the destination and source offset, and language context parameters. You must always call the open procedure before this file, or you will raise an ORA-22889 for an unopened file.

The procedure has the following prototype:

```
LOADCLOBFROMFILE(dest_lob => destination_clob_locator
,src_bfile => source_bfile
,amount => amount
,dest_offset => destination_offset
,src_offset => source_offset
,bfile_csid => bfile_csid
,lang_context => language_context
,warning => warning)
```

## LOADFROMFILE 过程

You call the loadfromfile procedure to copy a physical file, treated as a BFILE, to a BLOB, CLOB, or NCLOB data type. The loadfromfile procedure is a pass-by-reference procedure for the destination LOB locator parameter. You must always call the open procedure before this file, or you will raise an ORA-22889 for an unopened file. The destination and source offset parameters use a default value of 1, and are therefore optional parameters.

The overloaded procedure has the following prototypes:

```
LOADFROMFILE(dest_lob => destination_blob_locator
,src_bfile => source_bfile
,amount => amount
[,dest_offset => destination_offset
[,src_offset => source_offset ]])
LOADFROMFILE(dest_lob => destination_clob_locator
,src_bfile => source_bfile
,amount => amount
[,dest_offset => destination_offset
[,src_offset => source_offset ]])
```

While this procedure works, you should consider using the loadblobfromfile or loadclobfromfile procedure first. They provide more control, and you can set language context for CLOB columns.

## SETOPTIONS 过程

You call the setoptions procedure to override the storage option of SecureFiles, or BLOB, CLOB, and NCLOB data types, in Oracle Database 12c. The setoptions procedure is a pass-by-reference procedure for the LOB locator parameter. You must always create a transaction to access a specific LOB locator.

The Oracle Database 12c documentation says you can change either the default column compression or deduplication settings. The documentation did not say, at time of writing, that you could override the default column encryption. However, encryption is one of three new constants added to the dbms_lob package in Oracle Database 12c. Full utility of these features may await a bug fix or the second release of Oracle Database 12c.

The overloaded procedure has the following prototypes:

```
SETOPTIONS(lob_loc => blob_locator
,option_types => option_type
,options => options)
SETOPTIONS(lob_loc => clob_locator
,option_types => option_type
,options => options)
```

## TRIM 过程

You call the trim procedure to trim unwanted content from CLOB, NCLOB, or BLOB data types. The trim procedure is a pass-by-reference procedure for the LOB locator parameter and requires a transaction context to change a LOB column value.

The overloaded procedure has the following prototypes:

```
TRIM(lob_loc => blob_locator
,newlen => new_length)
TRIM(lob_loc => clob_locator
,newlen => new_length)
```

## WRITE 过程

You call the write procedure to write data to a CLOB, NCLOB, or BLOB data type beginning at a specified offset. The default offset is 1. Beginning in Oracle Database 11g, you should consider using the fragment_insert or fragment_replace procedure instead of the write procedure.

The overloaded procedure has the following prototypes:

```
WRITE(lob_loc => blob_locator
,amount => amount
,offset => offset
,buffer => raw_buffer)
WRITE(lob_loc => clob_locator
,amount => amount
,offset => offset
,buffer => character_buffer)
```

## WRITEAPPEND 过程

You call the writeappend procedure to append data to the end of a CLOB, NCLOB, or BLOB data type. The overloaded procedure has the following prototypes:

```
WRITEAPPEND(lob_loc => blob_locator
,amount => amount
,buffer => raw_buffer)
WRITEAPPEND(lob_loc => clob_locator
,amount => amount
,buffer => character_buffer)
```

## 自省方法

Introspection methods let you discover something about the value in the instance of a data type. Some of these methods should look familiar because they're staples in working with strings.

### COMPARE 函数

You call the compare function to check whether two LOBs of the same data type are equal or two LOB fragments of the same data type are equal. The function is a pass-by-value module. It works with BLOB, CLOB, NCLOB, or BFILE data types. The compare function works in both SQL and PL/SQL environments. It returns a 0 when the two LOBs (or LOB fragments) are equal and a 1 when they're not.

