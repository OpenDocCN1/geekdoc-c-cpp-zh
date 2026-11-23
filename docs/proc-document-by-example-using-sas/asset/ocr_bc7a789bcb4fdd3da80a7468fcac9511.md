# The Final Version of the Example Document

Program 7.22 adds the remaining labels and adjusts some titles. Now, the example report is ready to go, either to print out on its own, or to cut and paste into a standard written report.

```
Program 7.22: Final Report
ods pdf file='Final Changes.pdf';
ods html file='final changes.html';
proc document name=myLib.chap7;
dir example\eg;
setlabel ^ "Height Weight study for SASHELP.CLASS Data," 1
obtitle parameterestimates#2.
obpgue parameterestimates#2;
obtitle parameterestimates#2;
obanote4 parameterestimates#2 "Comments here, mean SOLELY to
illustrate the OBANOTE statement are not";
obanote5 parameterestimates#2 "intended to illustrate or recommend
generally accepted statistical procedure." 3
/* get the bookmarks right */
setlabel parameterestimates#1 "Table 1: Weight vs. Height for Females";
setlabel footplot#1 "Graph 1: Line of Best Fit (Females)";
setlabel parameterestimates#2 "Table 2: Weight vs. Height for Males";
setlabel footplot#2 "Graph 2: Line of Best Fit (Males); 4
run;
replay;
run;
run;
quit;
ods pdf close;
ods html close;
```

+   1 Setting labels makes the bookmark section easier to read. A label is set both for the main folder example#1 and the main folder reg#1. These labels change the emphasis from the contents of the folder to their purpose.

+   2 Inserting a page before the table and graph for SEX=M sets it apart and also makes the titles for parameterestimates#2 visible on the page. Since most of the introductory material was printed on the first page, the second title is limited to reprinting the BY line.

+   3 If you have to change the wording of any context item, you can do so by submitting another OBANOTE, OBBNOTE, OBTITLE, OBSTITLE, or OBFOOTN statement on the existing object to update the text.

+   4 Again, setting the labels makes the document listing and bookmarks, when they appear, more readable. The footnote is not part of the document; it is the active footnote. It was easier to do this as the active footnote so that you do not have to add it to every object.

Output 7.20 shows the result of all the changes.

```
Output 7.20: Final Version of the Example Document
```

Bookmarks