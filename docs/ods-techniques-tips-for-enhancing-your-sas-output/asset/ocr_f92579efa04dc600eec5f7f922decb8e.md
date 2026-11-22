We now have a new document that references the output objects in our original document. If we replay this document to a destination that supports tables of contents, we will see the same result as in the previous tips.

```
ODS HTML FRAME="test.html" CONTENTS="testc.html"
       BODY="testb.html";
```

```
PROC DOCUMENT NAME=newdoc;
       REPLAY;
RUN;
QUIT;
```

```
ODS HTML CLOSE;
```

Figure 8.4 shows the output.

# Figure 8.4: Custom table of contents structure created using an ODS Document with links

![](bbox=[0.06, 0.46, 0.96, 0.73])

# Using Links to Create Aggregate Reports

The previous tip demonstrated how to use links to create a new report with a custom structure. However, there’s no reason that you can’t use the same technique to create a new report that is an aggregate of multiple other reports. The method is exactly the same as the previous tip, but it uses multiple source documents. Let’s create the new source documents first.

```
ODS DOCUMENT NAME=doc1;
PROC MEANS DATA=sashelp.class;
```