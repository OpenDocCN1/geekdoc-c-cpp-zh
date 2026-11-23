# # ODS without the Document Facility

To get a sense of the role of the ODS Document Facility within ODS, you first need a basic knowledge of how ODS works without the Document Facility. This is illustrated through the following example program.

Creating output with ODS consists of three steps: opening one or more destinations, using SAS procedures to create output, and closing the destination. Closing the destination triggers the destination to convert its copy of the procedure output to a final output form. Final output allows users who do not have SAS to view the file. In Program 2.1, this output takes the form of a PDF file and an HTML file.

Although Program 2.1 is very simple, it does illustrate several important aspects that all ODS must have. In addition, the description of how Program 2.1 works is meant as a model. It is not a technically precise description of how ODS works, but it should be sufficient to help you understand how the ODS Document Facility interacts with the rest of ODS.

```
Program 2.1: Sending SAS Output to an ODS Destination
ods html file="curious.html";
ods pdf file="curious.pdf";
title "MPG";
proc means data=sashelp.cars;
   var mpg highway;
run;
ods pdf close;
ods html close;
```

+   1. The first two lines open two destinations. You can have as many open as you want to have. Two will suffice for the purpose of this demonstration. The destinations are programs that will convert the MEANS procedure output to an external format, once they get permission to proceed. For now, the destinations will wait until they get the signal to continue.

+   2. Meanwhile, the MEANS procedure produces tabular (and depending on the additional parameters supplied, possibly graphical) output, which ODS stores in an intermediate form as tabular data. For the purpose of this example, please accept the simplification that all ODS output, even graphical output, is represented as tabular data.

+   3. The RUN statement is critically important. It signals to ODS to bundle up the previous MEANS statement, execute it, and send the output to a file area. At this point, this secret buffer contains what will be called preformatted output. This is output that has all the information another destination would need to create an external file. This information would include the data table itself and instructions for formatting it.

+   4. The CLOSE statement closes the file. At this point, the PDF and HTML files convert their output stored in memory to their final format and send the result to a disk file. Also, the files become visible to the operating system. Before you close the files, the pending output is just sitting in memory, waiting. In short, until the destinations are closed, nothing happens. Procedure output from other programs continues to accumulate in the destination's buffer area until the destination is closed.