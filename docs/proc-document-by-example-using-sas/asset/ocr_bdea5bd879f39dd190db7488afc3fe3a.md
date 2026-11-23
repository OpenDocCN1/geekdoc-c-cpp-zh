![](bbox=[0.05, 0.01, 0.7, 0.5])

To make additional annotations, you could put this graph back into your document, and use all of the annotation techniques to give the document additional context, such as updated footnotes, footnotes, afternotes, or document notes.

Program 8.7 shows how to create these new exhibits, stored in their own folder in mylib.quickstart. Although this program is essentially Program 8.6 with different header information, it is included as a review of existing material. Labels were added to make the output from the LIST statement easier to read, and both before- and after-notes create additional insight into the graphical output. Furthermore, this output remains available to you in folder new_exhibits for replay at any time. Now, in addition to just “output,” you have a presentation combining data with insight. You can easily add a replay of this presentation, conveniently stored in a separate folder, to the output that you present to your audience.

```
Program 8.7: Output Stored and Annotated
ods html file="program 8.7.html";
ods graphics / width=3.5in height=3in;
proc document name=mylib.quickstart;
dir new_exhibits;
dir sgpanel;
setlabel sgpanel#1 'SUV and Sedan';
setlabel sgpanel#2 'Sports and Truck';
setlabel sgpanel#3 'Wagons';
list / details;
obtain sgpanel#1 'Analyses of City MPG by Origin and Type';
obtain sgpanel#2 'Notice that USA has lowest MPG in City Mileage for Sports Cars';
```