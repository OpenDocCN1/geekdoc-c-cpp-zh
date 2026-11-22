# # Operating on a Document Using CALL EXECUTE

This tip is just as much a tip about the CALL EXECUTE function as it is a tip about a document, but it demonstrates a way to work on documents in a more automated fashion. In this tip, we will capture the contents of PROC DOCUMENT's LIST statement and loop over it with a DATA step. In the DATA step, we can use CALL EXECUTE to operate on each of the paths in the document. It's easier than it sounds but does take a few steps, so let's look at some code.

The code below does the steps described above. The macro that is called for each path in the document strips all titles, footnotes, notes, and page breaks from the output objects.

```
/* create a document */
ODS HTML FILE='before.html';
ODS DOCUMENT NAME=mydoc(WRITE);
PROC CONTENTS DATA=sashelp.class;
RUN;
PROC MEANS DATA=sashelp.class;
VAR height weight;
RUN;
ODS DOCUMENT CLOSE;
ODS HTML CLOSE;
```

```
/* list the contents of the document to a data set */
PROC DOCUMENT NAME=mydoc;
ODS OUTPUT properties=doclist;
LIST / LEVELS=ALL;
RUN;
```

```
/* strip all notes, titles, and page breaks */
/*%macro strip_obj( docname, path );*/
PROC DOCUMENT NAME=&docname;
OBBNOTE &path;
OBANOTE &path;
OBTITLE &path;
OBSTITLE &path;
OBFOOTN &path;
OBPAGE &path / DELETE;
OBPAGE &path / AFTER DELETE;
RUN;
```