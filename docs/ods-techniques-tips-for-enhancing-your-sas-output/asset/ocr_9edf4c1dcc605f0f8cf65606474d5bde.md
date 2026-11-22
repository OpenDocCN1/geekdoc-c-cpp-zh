```
VAR height weight;
RUN;
ODS DOCUMENT CLOSE;
```

```
ODS DOCUMENT NAME=doc2;
PROC CONTENTS DATA=sashelp.class;
RUN;
ODS DOCUMENT CLOSE;
```

Now that we have multiple source documents to use, let's create a new document that references output objects from them.

```
PROC DOCUMENT NAME=newdoc(WRITE);
MAKE report;
SETLABEL report 'Aggregate Report';
DIR report;
```

```
LINK \work.doc1\means\summary to obj1;
SETLABEL obj1 'Height and Weight Means';
```

```
LINK \work.doc2\contents\dataset\variables to obj2;
SETLABEL obj2 'Variable Information';
RUN;
```

Now we can replay this document to create an aggregate report.

```
ODS HTML;
PROC DOCUMENT NAME=newdoc;
REPLAY;
RUN;
QUIT;
```

```
ODS HTML CLOSE;
```

Figure 8.5 shows the output. As you can see, we are using output objects from multiple documents to create our new report. This technique is a nice way to aggregate information