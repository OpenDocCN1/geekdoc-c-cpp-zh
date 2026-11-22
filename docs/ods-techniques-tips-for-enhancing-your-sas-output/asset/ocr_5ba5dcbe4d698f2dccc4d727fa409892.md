The TAGSETS.MSOFFICE2K output is really HTML with some extra information added to it to help Excel import the document properly and add support for native Excel features such as formats and formulas. It does work well with styles and images. It also allows you to embed native Excel formats, but doesn’t create multiple worksheets.

# HTML

Using ODS HTML for inputting to Excel is more of a last ditch effort. Excel will import the file, but no native Excel functionality is addressed.

# TAGSETS.CSV

One other format that you can use to get data into Excel is comma-separated values (CSV) from TAGSETS.CSV. This is a very minimalistic approach since you will not get any style information, graphs, or native Excel functionality.

# Displaying Help

All three of the destinations used to create Excel output (TAGSETS.EXCELXP, TAGSETS.MSOFFICE2K, and HTML) have a built-in help system to display options. HTML and TAGSETS.MSOFFICE2K don’t have a lot to display, but TAGSETS.EXCELXP has literally dozens of options. The syntax to display the help information is as follows.

```
ODS TAGSETS.EXCELXP OPTIONS(DOC='help') FILE='help.xml';
```

```
ODS TAGSETS.MSOFFICE2K OPTIONS(DOC='help')
FILE='help.xls';
```

```
ODS HTML OPTIONS(DOC='help');
```

The FILE= option on the first two is required even though, at this point, we aren’t generating any output. Note that this help information is only for options specified in the OPTIONS(...) option, not the statement options such as FILE=, STYLE=, etc.

# Using Excel Formats

Using native Excel formats is usually the first thing that people want to do when getting their output from ODS to Excel. Luckily, TAGSETS.EXCELXP and TAGSETS.MSOFFICE2K have ways for you to pass a true Excel format to the document to be used by Excel. The two methods, however, are somewhat different.

For TAGSETS.EXCELXP, the way to pass formats to the document is to use the TAGATTR= style attribute. This is a quoted string that accepts various native Excel