# ORDER= Option

The default order is to list the document in the order in which the entries were added to the document. This order can be specified by using ORDER=INSERT, or by omitting the ORDER option altogether. INSERT is the default.

ORDER=ALPHA displays the listing in alphabetical order by pathname. This option is particularly helpful when looking within the output folder for a specific procedure. For example, it is easier to see the fit\weight output if the paths are displayed alphabetically.

ORDER=DATE is displayed in ascending order by creation date.

For the examples that are outlined in the first five chapters, ORDER=DATE produces output that is equivalent to ORDER=INSERT because output is inserted in the order that it was created. If you change the default order thorough MOVE or COPY statements, these two orderings might be different.

Program 4.12 shows some of the options. There is no option that uses descending order. ORDER is always ascending.

As a side note, Program 4.12 uses a different title for each LIST statement output. This approach works because the DOCUMENT procedure is interactive, and can support multiple RUN groups. This also means that you can add a different title for each RUN group. This is not a feature of the DOCUMENT procedure in particular, but of RUN groups in general.

```
Program 4.12: Possibilities for the ORDER= Option
ods html file="program 4.12.html";
proc document name=temp;
title "Alpha Order";
list /levels=1 details order=alpha;
run;
title "Insert Order";
list /levels=1 details order=insert;
run;
title "Date Order";
list /levels=1 details order=date;
run;
quit;
ods html close;
```