# The LIBRARY= Option

The LIBRARY= option, which can also be aliased as LIB=, produces a list of documents in the specified library. Since its function is so similar to the DOC statement with no options, no additional examples are provided. One helpful use of this command is to list all documents in the WORK library. To avoid losing these when the session closes, you must copy these documents to a permanent item store.

# Program 6.25: Listing Temporary Documents

```
ods html file='program6_25.html';
title 'Temporary';
proc documents;
doc lib=work;
run;
quit;
ods html close;
```

Output 6.11 shows the temporary documents that were created for this chapter. You might have additional documents in your system.

# Output 6.11: Listing of all Documents in the WORK Library

# Temporary

## Documents

| Obs | Name | Label |
| :--- | :--- | :--- |
| 1 | Work.Chap7 | |
| 2 | Work.Firstdoc | Temporary Copy of MYLIB.FIRSTDOC to demonstrate destructive operations |