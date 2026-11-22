```
PARENT = styles.htmlblue;
CLASS Header, RowHeader /
BACKGROUNDIMAGE =
'linear-gradient(top, gray, white 40%)'
;
END;
RUN;

ODS HTML STYLE=MyStyle;

PROC PRINT DATA=sashelp.class(OBS=5);
RUN;

ODS HTML CLOSE;
```

Figure 5.8 shows the output from the code above.

# Figure 5.8: Using gradient backgrounds

![](bbox=[0.06, 0.47, 0.96, 0.72])

# Preserving White Space

There may be times when you want the white space in a data cell to be preserved. Normally, web browsers will collapse all white space down to a single character. However, there is an attribute that allows you to indicate that you want whitespace to be treated differently than that. It is the aptly named WHITESPACE style attribute.

The two most common values of WHITESPACE are NOWRAP and PRE. NOWRAP still collapses whitespace, but it won’t wrap the content into lines. PRE doesn’t collapse whitespace and only puts line breaks in where they were in the data.