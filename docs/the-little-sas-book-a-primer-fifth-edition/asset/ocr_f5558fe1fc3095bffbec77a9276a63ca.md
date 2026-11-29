```
Output Added:
===============
Name:  Summary
Label: Summary statistics
Template:  base.summary
Path:  Means.ByGroup1.Summary
===============
NOTE: The above message was for the following by-group: Color=red

Output Added:
===============
Name:  Summary
Label: Summary statistics
Template:  base.summary
Path:  Means.ByGroup2.Summary
===============
NOTE: The above message was for the following by-group: Color=yellow
```

# ODS SELECT statement

Once you know the names of the output objects, you can use an ODS SELECT (or EXCLUDE) statement to choose just the output objects you want. The general form of an ODS SELECT statement is

> The PROC step with the output objects you want to select
> ```SAS
> ODS SELECT output-object-list;
> RUN;
> ```
> where *output-object-list* is the name, label, or path of one or more output objects separated by spaces. By default, an ODS SELECT statement lasts for only one PROC step, so by placing the SELECT statement after the PROC statement and before the RUN, you are sure to capture the correct output. ODS EXCLUDE statements work the same way except you list output objects that you want to eliminate.

# Example

This program runs PROC MEANS again using the GIANT data set, and an ODS SELECT statement to select just the first output object: Means.ByGroup1.Summary.

```
```SAS
PROC MEANS DATA = giant;
    BY Color;
    ODS SELECT Means.ByGroup1.Summary;
RUN;
```
```

Here are the results containing just the first BY group.

# The MEANS Procedure

# Color=red

| Variable | N | Mean | Std Dev | Minimum | Maximum |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Days | 6 | 83.3333333 | 4.0824829 | 80.0000000 | 90.0000000 |
| Weight | 6 | 2.5833333 | 1.2812754 | 1.5000000 | 5.0000000 |