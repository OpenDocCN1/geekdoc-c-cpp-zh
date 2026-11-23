# Replay with the LEVELS= Option

Since this chapter is mainly concerned with folder management, this section focuses on an application of folder management. In Chapter 5, “The REPLAY Statement,” you were promised a meaningful example of the REPLAY statement with the LEVELS= option. Now that you can create a folder that consists primarily of output objects, and place them at a desired level of your document, it’s time to see a rather creative way of controlling how the table of contents appears.

In her SAS Global Forum 2011 Conference paper, Bari Lawhorn shows how you can change the bookmarks in ODS output by modifying the document’s structure. The programs here show a simple application, and the paper goes beyond the DOCUMENT procedure into the topic of customizing tables of contents. She applies similar methods using the DOCUMENT procedure to customize the table of contents of a PDF file. The paper also presents some interesting facts about tables of contents beyond just what the document can influence. This section is heavily influenced by this paper, and it is used here with permission.

Consider the task of creating a PDF file consisting of all graphical output from your project. Program 6.34 would do the job adequately.

```
Program 6.34: Displaying All Plots in a Project
title 'All Graphics';
ods pdf file="allplots.pdf";
proc document name=mylib.firstdoc;
replay /(where=(_type_='Graphic'));
run;
quit;
ods pdf close;
```

Output 6.18 shows the results.

Output 6.18: Table of Contents Derived from Label Path

![](bbox=[0.03, 0.56, 0.45, 0.93])

By reorganizing output into a second document with a flatter organization, the table of contents becomes flatter as well, and perhaps easier to read.