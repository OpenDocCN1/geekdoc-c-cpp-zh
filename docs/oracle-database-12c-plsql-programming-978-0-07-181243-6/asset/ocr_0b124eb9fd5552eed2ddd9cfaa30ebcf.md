```
19	IF ORA_IS_ALTER_COLUMN(iv_column_table(i)) OR
20	ORA_IS_DROP_COLUMN(iv_column_table(i)) THEN
21	INSERT INTO logging
22	(message)
23	VALUES
24	(ora_dict_obj_owner||'.'||
25	ora_dict_obj_name||'.'||
26	iv_column_table(i)||' column dropped.');
27	END IF;
28	END LOOP;
29	END IF;
30	END;
31	/
```

Line 2 instructs the trigger to run when an ALTER statement runs against the schema. Line 15 checks whether an ALTER TABLE statement fired the trigger. Lines 19 and 20 check whether the change touches a column of interest, like the standard who-audit columns. The following statement would fire the preceding trigger if a sample table exists with a last_updated_by column:

```
SQL> ALTER TABLE sample1
2 DROP COLUMN last_updated_by;
```

Querying the message column of the logging table, you would find the following message:

```
MESSAGE
VIDEO.SAMPLE1.LAST_UPDATED_BY column dropped.
```

This is very useful if you want to guard against changing standard who-audit columns, like CREATED_BY, CREATION_DATE, LAST_UPDATED_BY, or LAST_UPDATE_DATE. These are security columns generally used to identify who last touched the data through the standard application programming interface (API). Anyone who change to columns like these can destabilize an API.

# ORA_IS_CREATING_NESTED_TABLE

The ORA_IS_CREATING_NESTED_TABLE function takes no formal parameters. It returns a true or false value as a BOOLEAN data type when you create a table with a nested table. You can use it like this:

```
BEGIN
IF ora_dict_event = 'CREATE' AND
ora_dict_obj_type = 'TABLE' AND
ora_is_creating_nested_table THEN
INSERT INTO logging_table
VALUES (ora_dict_obj_name||'.'||' created with nested table.');
END IF;
END;
```