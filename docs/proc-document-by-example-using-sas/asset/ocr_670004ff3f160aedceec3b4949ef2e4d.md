# The ODS TRACE Statement

The ODS TRACE statement displays to the log (or listing) all relevant information about an output object each time ODS produces one.

Here is the syntax of the ODS TRACE statement:

```
ODS Trace [ON|OFF] [/ [LABEL|EXCLUDE|LISTING] ] ;
```

Here is a description of each option:

> LABEL: Shows full label paths in addition to the more succinct ODS names.
> EXCLUDE: In addition to showing the output that was sent to the destination, also shows entries for output that is excluded using the ODS EXCLUDE statement. This is covered later in this chapter.
> LISTING: Sends ODS TRACE output to the LISTING destination as well as to the log.

Program 2.2 shows an example of using ODS TRACE to track the output from the UNIVARIATE procedure.

# Program 2.2: Demonstrating the ODS TRACE Statement

```
ods trace on / label;
ods html file="Program 2.2.html" style=minimal;
proc univariate data=class;
   var height age /histogram;
   qqplot age;
run;
ods html close;
ods trace off;
```

When you declare your destination, in addition to supplying an output file, you can also supply an ODS STYLE. This program creates an HTML file using the minimal style. Supplied by SAS, this style prints output in black and white with minimal ornamentation. A list of currently available ODS styles appears in the appendix. For more information about styles and their use, see Output Delivery System: The Basics and Beyond.

Output 2.1 shows the trace output for some of the tables that are produced by the program. The TRACE output is presented alongside its corresponding HTML output. The full output from Program 2.2 contains 17 separate output objects, which is far too many to illustrate in this fashion.

Let's look at the parts of the trace output in detail. As mentioned before, the path contains all the information needed to describe each output object that is sent to a destination. The far right component of the path is the ODS name of the object, which is also listed as the first line of the trace output. You will use the ODS name when creating SELECT and EXCLUDE lists, to be covered later in this chapter.

The first object displayed is named moments. The second is named basicmeasures. The next three objects, as they would appear in your output are TestsForLocation, Quantiles, and ExtremeObs. They are not shown on Output 2.1 in the interest of saving space. The far left of the pathname is the