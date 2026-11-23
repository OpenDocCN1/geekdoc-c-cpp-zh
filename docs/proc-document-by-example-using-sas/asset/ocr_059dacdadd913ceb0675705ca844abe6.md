The second LINK TO statement 4 omits the LABEL option, just for the sake of demonstration. The default position, if no positioning argument is given is LAST, so the link to the USA Truck output will appear after that for ASIA.

The final section shows what the directory looks like. The DIR ^^ statement 5 sets the current directory back to the parent of the LINKDIR#1 folder, namely the root level. The output shows the source and target for each of the links created.

The first link, 3 has the label of the source object, and the second label is blank. To solidify the concepts source and target, for this example the path \linkdir#\asia_trucks#1 is the target and \mylib.quickstart\Univariate#1\ByGroup#4#1 is the source. The same is true for the second link, 4.

Even if you use the LABEL option to create your links, you can still change it with the SETLABEL statement, as often as you want. Doing so will not affect the link’s source data or its label.

Output 10.4: A Document Consisting of Links to Another Document

Listing of: 'Work.Softly\
Order by: Insertion
Number of levels: 2

| Path | Type | Size in Bytes | Template | Label |
|---|---|---|---|---|
| \linkdir#1 | Dir | | | Truck Comparison |
| \linkdir#1\asia_truck#1 | Link | 32 | | Origin=Asia Type=Truck |
| \linkdir#1\usa_truck#1 | Link | 33 | | |

Program 10.6 shows that the REPLAY statement works on links and reproduces the output from the source document.

Program 10.6: Reproducing the Output from the Source Document

```
ods html file="program10_6.html" style=defaultbigger;
proc document name=softly;
replay linkdir; /* or just replay if there is only this one folder */
run;
quit;
```

The output is voluminous, and similar to that in Chapter 1, “Introduction and Quick-Start Guide,” so it is omitted. However, it does illustrate a short, convenient way to replay a specific set of output that interests you. In this case, that output is a comparison of truck data between USA and Asia. Although a similar result could be accomplished with WHERE= options, using a link is more compact, so it is easier to specify a group of related output. When it comes time for somebody not familiar with your project to review the output, they can focus quickly on the relevant output because it is all stored together in a conveniently labeled folder. Because they are links, you can create groups of output without having to make a copy of each and every output you want.