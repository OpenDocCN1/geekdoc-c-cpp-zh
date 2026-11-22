```
character_set VARCHAR2(12);
offset INTEGER := 1;
source BLOB;
-- Convert character length to byte length.
FUNCTION byte_length(n BINARY_INTEGER) RETURN BINARY_INTEGER IS
  al32utf8 BINARY_INTEGER := 2;
  utf8 BINARY_INTEGER := 3;
BEGIN
  -- Find database instance character set.
  SELECT value
  INTO character_set
  FROM database_parameters
  WHERE parameter_name = 'NLS_CHARACTERSET';
  -- Branching sizing for Unicode.
  IF character_set = 'AL32UTF8' THEN
    RETURN n / al32utf8;
  ELSIF character_set = 'UTF8' THEN
    RETURN n / utf8;
  END IF;
END byte_length;
BEGIN
  -- Change column value in existing row.
  UPDATE sample2
  SET sample_blob = empty_blob()
  WHERE sample_id = 1
  RETURNING sample_blob INTO source;
  -- Append to empty BLOB column.
  -- Read 32 KB chunks from source.
  dbms_lob.writeappend(source, BYTE_LENGTH(LENGTH(buffer)), buffer);
  -- Read sample_blob into source.
  SELECT sample_blob INTO source FROM sample2 WHERE sample_id = 1;
  dbms_lob.read(source, amount, offset, buffer);
  dbms_output.put_line(buffer);
END;
/
```

The UPDATE statement uses the RETURNING INTO clause to create a transactional opening to the BLOB column. The source variable of the RETURNING INTO clause acts as an implicit bind variable that you can see by peeking into the SGA. The local byte_length function divides any Unicode character set length to arrive at the byte code length. You would need to modify that function when using other multibyte character sets. If you fail to convert the byte width of the BLOB variable, you raise an ORA-21560 error. This happens because the amount parameter is larger than the actual number of bytes in the buffer parameter of the dbms_lob.writeappend function.

![](bbox=[0.05, 0.83, 0.13, 0.9])

**TIP** If you try to update a row that doesn't exist with the dbms_lob .writeappend procedure, you'll raise an ORA-22275 exception, which indicates an invalid LOB locator is specified in the function call. This actually means there is no row where you can insert the LOB value.