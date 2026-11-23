# The NAME= Option

The NAME= option specifies the current document for the statements that are issued in the DOCUMENT procedure. All DOCUMENT procedure statements require a current document. The sole exception is the DOC statement. If you do not provide one, most DOCUMENT procedure statements will return an error, as Display 4.1 demonstrates. Note that in the code submitted, there was no current document when the LIST statement was submitted.

# Display 4.1: The LIST Statement without a Current Document

```
1 proc document;
2 LIST;
3 RUN;

ERROR: You have not specified a current document.
4 QUIT;

NOTE: PROCEDURE DOCUMENT used (Total process time):
 real time 0.00 seconds
 cpu time 0.00 seconds
```

You can specify a current document either by using the NAME= option or by providing an absolute pathname, as in the following program:

```
proc document;
/* mylib.first doc temporarily becomes the current doc */
libref mylib.firstdoc;
run;
```

It is easier to provide a current document so that you do not have to enter the absolute pathname for every command.

Unlike some SAS procedures that take the last DATA set used as a default argument, there is no such default for the current document in the DOCUMENT procedure. Therefore, remember to provide a current document.

Here is the syntax for the NAME= option:

```
NAME=<libref.>member-name(access option)
```

Program 4.1 shows a simple but useful application of the DOCUMENT procedure: namely, the listing and replaying of a document. This provides a table of contents along with the replayed output.

# Program 4.1: Starting the DOCUMENT Procedure Using the NAME= Option

```
proc document name=mylib.firstdoc;
/* update is the default access mode */
list /details; /* details option needed to see labels */;
run;
replay;
run;
quit;
```

The listing part of the output from this program is shown in Output 4.1. In order to fit the table on the page, some columns were omitted. Your output may have more columns.

# Output 4.1: A View of the Document mylib.firstdoc with Labels