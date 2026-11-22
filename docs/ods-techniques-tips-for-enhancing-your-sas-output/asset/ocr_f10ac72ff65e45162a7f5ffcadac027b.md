# Output 2.1: Output Object Trace Information

Output Added:
----------------
Name: Summary
Label: Summary statistics
Template: base.summary
Path: Means.Summary
Label Path: 'The Means Procedure'.'Summary statistics'
----------------

# Selecting and Excluding Output Objects

There may be times when you want to exclude some of the outputs from a procedure, or conversely, display only some outputs. This is possible with the use of the ODS SELECT and ODS EXCLUDE statements.

This method is a two-step process. First you turn on output object tracing, using ODS TRACE ON; to get the name of the output object that you want to select or exclude, then you use the ODS SELECT/EXCLUDE statement to enable or disable it.

We saw an example of using ODS TRACE ON in the tip on “Displaying Output Object Information”. We will use it with PROC CONTENTS here in the following code:

```
/* First pass to get output object names */

ODS TRACE ON;

PROC CONTENTS DATA=sashelp.class;
RUN;

/* Select just the Variables output object */

ODS SELECT Variables;

ODS HTML;
PROC CONTENTS DATA=sashelp.class;

RUN;
ODS HTML CLOSE;
```