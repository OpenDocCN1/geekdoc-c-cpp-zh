with the help of its graphics catalog. Program A3_2 shows that the document will replay correctly in a new session of SAS so long as the permanent graphics catalog sasuser.gstuff is still present.

# Program 3A.2: Replaying a Graph Stored in a Graphics Catalog

```
proc document name=sasuser.graphdoc;
replay gehart;
run;
ods output close;
quit;
```

Output 3A.2 shows the replayed graph. You can also replay GRSEGs directly from the catalog with the GREPLAY procedure. However, once rendered as a GRSEG it is not possible to change the appearance of graphical elements such as bar color or spacing unless you re-run the original analysis. Such an exercise is not in the spirit of this book.

# Output 3A.2: Replaying a Graph Stored in a Catalog

![](bbox=[0.02, 0.285, 0.48, 0.555])

Although it is not possible to change the graph itself, you may add titles, subtitles, and after notes to these graphs, as discussed in Chapter 7, “Customizing Output.” In order to see the titles, you need to use the NOGTITLE option on your ODS <destination> statement. You can also use the file management commands from Chapter 6, “Managing Folders.” The final example of this section shows the graph with some annotation. For the value of the macro variable &objname, use the name of the current graphics object shown on the bottom line of Output 3A.3.

# Program 3A.3: Adding Titles and Notes to a Graph

```
ods html file="replay_cat.html" nogtitle;
%let objname=gehart1;
proc document name=sasuser.graphdoc;
list / levels=all;
run;

dir gehart1;
odtitle &objname. "catalog graphics";
obstitle &objname. "appendix 3";
obstitle2 &objname. "another subtitle";
/* obannot also possible */
replay &objname.;
run;
quit;
ods html close;
```