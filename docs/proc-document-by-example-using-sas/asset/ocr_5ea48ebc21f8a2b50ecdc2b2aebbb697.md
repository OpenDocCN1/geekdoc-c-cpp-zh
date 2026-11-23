# Replaying to All Open Destinations

If you have not yet built the MYLIB.FIRSTDOC document, it can be created by running Program 3.1 followed by Program 3.4. The combined program is available on the SAS Press author page for this book at support.sas.com/tuchman. You have already seen a replay of the entire document using a REPLAY statement with no arguments. Therefore, the first example in this chapter shows you how to select a single object for replay.

```
Program 3.1: Default Behavior of the REPLAY Statement Is to Replay to all Open Destinations
ods pdf file="programs_1_pdf";
ods html(id=bluesh) file="programs_1.html"
    NEWFILE=NONE;
newfile=none style=htmlblue 1 2
ods html(id=serious) file="chap5_simple.html" style=statistical;
ods tagsets.excelxp file="chap5.xmt";
ods listing close;
proc document name=mylib.firstdoc(read); 3
replay univariate#1 by group 1#1 height moments; 4
run; 5
quit;
ods _all_ close; 6
```

This example shows quite a number of destinations open at once. An ODS document lets you experiment with different destinations as well as styles, all without rerunning the original code. This example also features two HTML destinations that are open at the same time with different settings for each.

+   1 NEWFILE=NONE sends all output to the HTML file that is specified, and does not try to create a separate file for each procedure.

The STYLE= statement takes as an argument an HTML style. You can write your own styles or use the ones provided with SAS. In order to concentrate on the document rather than ODS style code, attention is restricted to styles that come with a standard installation of SAS. If you are advanced in ODS and know about writing your own styles, and thus can ensure that your styles are correctly placed on the ODS PATH, feel free to use them instead of the standard SAS styles. Custom styles enhance your power with the ODS document.

In this example, notice that the change of a single keyword, notably the style name after the STYLE= option, can enhance your document's appearance. You do not need an ODS document to use styles, of course. However, the ODS Document Facility makes it easier to try several styles to find the presentation statement that fits your message.

ODS styles that this book refers to are listed in the appendix.

+   2 This statement completes the opening of all of the ODS destinations for this program. The ODS destinations that are used here include two HTML files, each with its own style, one PDF destination, and one spreadsheet destination using the TAGSETS.EXCELXP destination. You might have two different versions of the same ODS destination open at the same time, provided they are distinguished by this ID= statement. Notice that the ID= value takes no quotation marks.

+   3 Open the document mylib.firstdoc in Read mode. This prohibits making any changes to the document.