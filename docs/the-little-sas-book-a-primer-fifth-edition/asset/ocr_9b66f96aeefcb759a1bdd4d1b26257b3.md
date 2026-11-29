# 8.10 Customizing Graph Attributes

When you create graphs, you want them to be attractive and easy to read. That's why SAS has style templates that have been designed specifically for use with graphs (listed in section 8.1). Still there may be times when you want stars instead of circles, or thicker lines, or a different color. Fortunately, the SGPLOT procedure includes options for controlling graph attributes. 9

To use these options, put them after a slash at the end of a basic plot statement. For example,

```
PROC SGPLOT;
SCATTER X = Score Y = HoursOfStudy / MARKERATTRS = (SYMBOL = STAR);
```

There are many options for controlling graph attributes. Some common ones are

+   - FILLATTRS = (attribute = value) specifies the appearance of a filled area. The only attribute is COLOR=.
+   - LABELATTRS = (attribute = value) specifies the appearance of axis labels. Attributes include COLOR=, SIZE=, STYLE=, and WEIGHT=.
+   - LINEATTRS = (attribute = value) specifies the appearance of a line. Attributes are COLOR=, PATTERN=, and THICKNESS=.
+   - MARKERATTRS = (attribute = value) specifies the appearance of a marker. Attributes are COLOR=, SIZE=, and SYMBOL=.
+   - VALUEATTRS = (attribute = value) specifies the appearance of axis tick labels. Attributes include COLOR=, SIZE=, STYLE=, and WEIGHT=.

Each attribute has many possible values. Here are just a few:

| Attribute | Possible Values |
|---|---|
| COLOR= | RGB notation such as #FF0000 (red) or named values such as RED, plus many others |
| PATTERN= | SOLID, DASH, SHORTDASH, LONGDASH, DOT, DASHDASHDOT, or DASHDOTDOT |
| SIZE= | numbers with the units CM, IN, MM, PCT, PT, or PX (the default) |
| STYLE= | ITALIC or NORMAL (the default) |
| SYMBOL= | CIRCLE, CIRCLEFILLED, DIAMOND, DIAMONDFILLED, PLUS, SQUARE, SQUAREFILLED, STAR, STARFILLED, TRIANGLE, or TRIANGLEFILLED |
| THICKNESS= | numbers with the units CM, IN, MM, PCT, PT, or PX (the default) |
| WEIGHT= | BOLD or NORMAL |