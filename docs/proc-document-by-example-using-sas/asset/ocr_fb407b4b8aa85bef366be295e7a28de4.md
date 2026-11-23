# BYGROUPS Option

You have learned how to create listings at various levels of detail, from a top-level list of folders at the lowest level of detail, down to a complete listing of every path and every detail of each path. Along the way, you saw how adding the DETAILS option can help you understand the contents of your document.

BYGROUPS is another option that makes reviewing output easier. As the name suggests, it is possible only when BY-group processing is used to create the SAS output that is stored in the document. When you add the BYGROUPS option to a LIST statement, the system adds an additional column for each BY-group variable.

Using the BYGROUPS option produces output only if it is listing a level of the directory tree that has output objects. For this reason, to ensure that all output is captured, it is safest to use this in conjunction with the LEVELS=ALL option.

```
Program 4.13: Entire Document Listing Including BY-Group Variables
ods html file="program4_13.html";
proc document name=mylib.morecars(read); 1
title "Univariate Output";
list univari ate /levels=all bygroups; 2
run;
quit;
ods html close;
```

+   Program 4.13 illustrates running the DOCUMENT procedure in Read mode. This ensures that nothing can be modified accidentally. This is a useful option while running the LIST and REPLAY operations.

+   The BYGROUPS option directs the LIST statement to display output objects that carry BY-group information. Only output objects are shown when you use the BYGROUPS option. Recall that output objects can be of type TABLE, GRAPH, CROSSTAB, REPORT, or EQUATION. It is necessary only to identify output objects. Most of the examples in the book will cover TABLE and GRAPH. As far as the DOCUMENT procedure is concerned, one output object is as easy to handle as any other is. The code that produced the BY-groups was the first REG procedure in Program 3.4.

Output 4.10 shows the output objects along with their BY-group variables. This makes it very easy to identify and retrieve the relevant output.

# Output 4.10: Showing BY-Group Variables for Output Objects