

it would if it were printed directly to the destination.

For example, you could use a FORMAT procedure statement to change an active format. See the section about temporary formats later in this chapter. Or, you could remove a column from a table by editing the procedure template's column statement.

This chapter shows an example of changing the appearance of the replayed output by changing a format and specifying a different style. Modifying a procedure's template is a more advanced example, and is deferred until Chapter 11, “Working with Templates.” If you leave templates and styles alone, the output will replay as it was when it was first created.

## REPLAY Statement Syntax

Here is the syntax of the REPLAY statement:

```
REPLAY pathname1 [(where-expression)],
pathname2(where-expression) ,
pathname3(where-expression) , ...
/ options
```

The REPLAY statement has the following options:

```
DEST=destination | (destination1 destination2 ...destination)
LEVELS=N|ALL
[ACTIVEFOOTN | ACTFOOTN ]
[ACTIVETITLE | ACTITLE];
```

Each option is discussed in turn.

## Replaying to All Open Destinations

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

- 1 NEWFILE=NONE sends all output to the HTML file that is specified, and does not try to create a separate file for each procedure.

The STYLE= statement takes as an argument an HTML style. You can write your own styles or use the ones provided with SAS. In order to concentrate on the document rather than ODS style code, attention is restricted to styles that come with a standard installation of SAS. If you are advanced in ODS and know about writing your own styles, and thus can ensure that your styles are correctly placed on the ODS PATH, feel free to use them instead of the standard SAS styles. Custom styles enhance your power with the ODS document.

In this example, notice that the change of a single keyword, notably the style name after the STYLE= option, can enhance your document's appearance. You do not need an ODS document to use styles, of course. However, the ODS Document Facility makes it easier to try several styles to find the presentation statement that fits your message.

ODS styles that this book refers to are listed in the appendix.

- 2 This statement completes the opening of all of the ODS destinations for this program. The ODS destinations that are used here include two HTML files, each with its own style, one PDF destination, and one spreadsheet destination using the TAGSETS.EXCELXP destination. You might have two different versions of the same ODS destination open at the same time, provided they are distinguished by this ID= statement. Notice that the ID= value takes no quotation marks.

- 3 Open the document mylib.firstdoc in Read mode. This prohibits making any changes to the document.

The REPLAY statement will now replay all of the output to all open destinations. Notice how the DOCUMENT procedure is able to use the same table to create differently styled versions of the same output to different destinations.

The RUN statement is critical. Without the RUN statement, the example produces no output! To create output, the DOCUMENT procedure needs to have a complete RUN group. RUN groups were discussed in the previous chapter.

```
ods document> File=file;
proc document;
list;
run;

replay;
run; /* both run statements are needed */
/* ODS Document close;
```

The ODS_ALL_CLOSE; statement closes all output, and replaces three individual CLOSE statements. Submit the ODS LISTING statement after your code to reopen the listing destination, if desired.

Output 5.1 shows the results.

### Output 5.1: Several Presentations of a Single Table

![](img/5e72b5a251c4c39180ac865deb58499c_134_0.png)

![](img/5e72b5a251c4c39180ac865deb58499c_134_1.png)

![](img/5e72b5a251c4c39180ac865deb58499c_134_2.png)

![](img/5e72b5a251c4c39180ac865deb58499c_134_3.png)

Spreadsheet

HTMLBlue Style of HTML

![](img/5e72b5a251c4c39180ac865deb58499c_134_4.png)

Statistical Style of HTML

## The DEST= Option

When you want finer control over which output is sent to which destination, use the DEST= option. Consider the following example, which shows the DEST option using MYLIB.FIRSTDOC as the example document. It shows how the same output can be rendered in different output formats.

## Replaying to Multiple Destinations

If you use the DEST= option instead of printing to all available destinations, you might specify multiple destinations for the same output by enclosing them in parentheses with spaces between them. For example, Program 5.2 sends the output from the REG procedure to an XML spreadsheet and to the HTML destination. This is a good time to mention that if there are graphs in your output, but your destination does not display graphs, the OUTPUT destination will ignore it and wait for the next object that it can display.

### Program 5.2: Illustrating Different Output Formats

```
/* some ODS destinations as program 5.1 */
proc document name=mylib.firstdoc;
replay reg / dest=(tags.excelp html(d=blush));
run;
quit;
```

### Output 5.2: Specifying Two Destinations Out of Several Possible Open Destinations

![](img/5e72b5a251c4c39180ac865deb58499c_136_0.png)

If a destination is open, and no output was sent to it, you might see this warning in the log as shown in Display 5.1. In this case, the PDF destination was open but received no output. However, there was no problem with your RUN group in this instance.

### Display 5.1: Log Warning

```
3657
3658  ods _all_ close;
NOTE: ODS PDF printed no output.
      (This sometimes results from failing to place a RUN statement before the ODS PDF CLOSE
      statement.)
```

## Replaying in a Different Order

The REPLAY statement permits the sending of output to multiple pathnames in a single command. For example, you could use this approach to reorder or subset your output. Program 5.3 shows a document replay and plays information in a different order than it was stored.

```
Program 5.3: Changing the Order of Replay
ods pdf file='program5_3.pdf';
proc document name=mylib.quickstart;
replay sgpanel, means / dest=pdf;
run;
quit;
ods pdf close;
```

The output now shows the variable listing from the CONTENTS procedure being printed after that of the MEANS procedure, even though it was stored at an earlier position in the document.

![](img/5e72b5a251c4c39180ac865deb58499c_137_0.png)

| # | Variable | Type | Len | Format | Label |
|---|---|---|---|---|---|
| 9 | Cylinders | Num | 8 | | |
| 5 | DriveTrain | Char | 5 | | |
| 8 | EngineSize | Num | 8 | | Engine Size (L) |
| 10 | Horsepower | Num | 8 | | |
| 7 | Invoice | Num | 8 | DOLLAR8. | |

## The LEVELS= Option

The LEVELS= option becomes more useful after you have learned the MOVE option.

Therefore, you will see examples of the LEVELS statement in Chapter 6, “Managing Folders,” after the discussion of COPY TO and MOVE TO statements.

This chapter covers routinely printing all output in a folder, which is the most common application. For most replay applications, it is necessary only to be aware of LEVELS=ALL, which is the default.

