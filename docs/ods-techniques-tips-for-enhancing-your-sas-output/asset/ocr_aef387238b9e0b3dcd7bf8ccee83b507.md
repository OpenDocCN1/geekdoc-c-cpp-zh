# Figure 6.8: RGBA colors on cells with a document background image

![](bbox=[0.06, 0.06, 0.96, 0.33])

# Creating Bitmaps of Tables

Normally when we think of tables, we assume that the application or device with which we are going to view them will support rendering of tables. And in most cases, that’s true. However, what if you didn’t want the application to render the table natively? Maybe you want to use the table that is rendered by SAS in another document, but you still want it to look like a table that is rendered by SAS. You can accomplish this task by using the ODS PRINTER destination.

The printer destination can do more than PDF and Postscript. It can write to any of the universal printer devices supported by SAS, which includes some bitmapped formats (GIF, PNG). To use them, you use the PRINTERPATH= option on the systemOPTIONS statement, although as of SAS 9.4 this feature was still pre-production Here is the basic syntax.

```
OPTIONS PRINTERPATH = ( printer-type fileref );
```

The value of PRINTERPATH consists of two parts: the universal printer type to use and a fileref for the output file. We are going to do an example of creating a PNG formatted image. Here is our code.

```
FILENAME pngfile 'mytable.png';
OPTIONS PRINTERPATH=(PNG pngfile) NONUMBER NODATE;
/* delete titles and footnotes so we just get a table */
TITLE;
FOOTNOTE;
```