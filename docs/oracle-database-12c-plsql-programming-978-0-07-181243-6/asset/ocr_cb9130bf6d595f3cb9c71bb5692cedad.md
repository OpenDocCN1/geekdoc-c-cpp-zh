You can use an EXCEPTION_INIT PRAGMA (a precompiler instruction) to map a user-defined exception to a standard Oracle exception. Using the EXCEPTION_INIT precompiler instruction is preferred to the standard exception message User-Defined Exception. The next program demonstrates mapping a related standard exception message to a user-defined exception:

```
SQL> DECLARE
 2   e EXCEPTION;
 3   PRAGMA EXCEPTION_INIT(e, -01422);
 4   BEGIN
 5    RAISE e;
 6   EXCEPTION
 7    WHEN others THEN
 8     dbms_output.put_line('SQLERRM ['||SQLERRM||']');
 9   END;
10  /
```

It prints the following output:

```
SQLERRM [ORA-01422: exact fetch returns more than requested number of rows]
```

You can use the RAISE_APPLICATION_ERROR function when you require a specialized error message. Unfortunately, this function limits you to an exception range between -20,001 and -21,999. If you use any number outside that range, you'll raise an ORA-20000 exception. The following demonstrates the SQLERRM result for a user-defined exception message:

```
SQL> BEGIN
 2   RAISE_APPLICATION_ERROR(
 3    -20001
 4   ,'An overriding user-defined error message.');
 5   EXCEPTION
 6    WHEN others THEN
 7     dbms_output.put_line('SQLERRM ['||SQLERRM||']');
 8   END;
 9   /
```

It raises the following to console:

```
SQLERRM [ORA-20001: An overriding user-defined error message.]
```

This section has demonstrated how you can use standard and user-defined exception messages. You've learned that you can only return standard messages unless you call the RAISE_APPLICATION_ERROR function.

# Miscellaneous Functions

These miscellaneous functions initialize large objects, perform advanced comparisons, and audit system environment variables. They are very powerful features in the PL/SQL language.

The BFILENAME, EMPTY_BLOB, and EMPTY_CLOB functions initialize large objects. The BFILENAME function defines a data structure for an external file. EMPTY_BLOB and EMPTY_CLOB initialize BLOB and CLOB data types, respectively.