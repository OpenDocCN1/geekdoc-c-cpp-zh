

| Variable | Value | Type |
| :--- | :--- | :--- |
| _TOTFREQ | 19 | Data |
| _SHOWNPARM | 1 | Data |
| _NPARM | 2 | Data |
| _SHOWEDF | 1 | Data |
| _EDF | 17 | Data |
| _SHOWMSE | 1 | Data |

## Swapping Templates during Replay

Previously, you learned that, except in special cases, the templates used by objects in a document are simply referenced, not stored, in the template. This means that the template used during replay might not be the same as the template used when the document was created. We can use this fact to create customized reports or even view the data in completely different forms when doing a replay.

One way of accomplishing this is to create your document in the usual fashion, then change the ODS path so that the new template is earlier in the path than the original template, and then replay the document. This does work, but it's a bit clunky. Luckily in SAS 9.4, a new option was added to the path components in the REPLAY statement of PROC DOCUMENT. Using this new option, we can replay using different templates without having to change the ODS path.

```
/* turn on tracing so we can get the template name */
ODS TRACE ON;

/* generate a document */
ODS DOCUMENT NAME=mydoc(WRITE);
ODS GRAPHICS ON;
PROC REG DATA=sashelp.class;
   MODEL weight=height;
RUN;
ODS DOCUMENT CLOSE;
```

```
/* define table using same name as the template
we want to replace. in this case, we are creating
a table using all of the default attributes */
PROC TEMPLATE;
   DEFINE TABLE Stat.REG.Graphics.Fit / STORE=work.xxx;
END;
RUN;

ODS HTML;

PROC DOCUMENT NAME=mydoc;
/* replay using standard template */
REPLAY \Reg#1\MODEL1#1\ObswiseStats#1
\Weight#1\FitPlot#1;

/* replay using our new non-graph template */
REPLAY \Reg#1\MODEL1#1\ObswiseStats#1
\Weight#1\FitPlot#1(STORE=work.xxx);
RUN;

ODS HTML CLOSE;
```

Figure 8.7 shows the output. Notice that originally the object was a graph, but the new template is a table template, so the representation changes drastically.

Figure 8.7: Swapping templates for two different representations of an object

![](img/04d1444625f83101f990f6a952c7f087_169_0.png)

| Upper 95% CL Mean | Lower 95% CL Mean | Height | Predicted Value | Upper 95% CL Predict | Lower 95% CL Predict | Weight | Observation Number |
|---|---|---|---|---|---|---|---|
| 105.276930 | 110.541694 | 60.000000 | 120.530910 | 101.506703 | 130.540567 | 112.300000 | 1.000000 |
| 65.208030 | 66.206553 | 65.000000 | 77.280825 | 102.268272 | 82.130512 | 84.300000 | 2.000000 |
| 117.892833 | 105.260253 | 66.300000 | 111.579758 | 136.038440 | 87.508678 | 89.300000 | 3.000000 |
| 107.289320 | 96.375544 | 62.300000 | 101.842542 | 126.136838 | 77.526327 | 102.300000 | 4.000000 |
| 110.546938 | 58.862089 | 63.500000 | 134.501642 | 178.865103 | 90.237969 | 152.300000 | 5.000000 |
| 89.107142 | 72.627489 | 67.300000 | 80.397616 | 106.209316 | 54.674668 | 93.300000 | 6.000000 |
| 82.206973 | 64.520830 | 65.000000 | 90.135052 | 114.628203 | 65.679278 | 94.300000 | 7.000000 |
| 106.288191 | 82.220793 | 62.000000 | 100.302478 | 124.903745 | 76.391211 | 112.300000 | 8.000000 |
| 102.591161 | 90.225735 | 62.200000 | 100.902473 | 124.063745 | 76.391201 | 94.300000 | 9.000000 |
| 53.952483 | 86.479251 | 59.000000 | 97.715867 | 111.568614 | 82.461521 | 99.300000 | 10.000000 |
| 70.182305 | 43.954363 | 61.300000 | 56.993334 | 84.103170 | 29.838368 | 53.300000 | 11.000000 |
| 113.419854 | 101.841692 | 64.300000 | 107.680278 | 132.076187 | 92.290269 | 93.300000 | 12.000000 |
| 82.619621 | 67.026059 | 63.000000 | 78.498846 | 101.662450 | 51.141422 | 77.300000 | 13.000000 |
| 123.234070 | 108.462219 | 65.000000 | 110.259551 | 140.076411 | 91.230778 | 112.300000 | 14.000000 |
| 149.545303 | 125.001159 | 72.000000 | 137.703261 | 164.154093 | 111.222619 | 153.300000 | 15.000000 |
| 119.889893 | 103.570593 | 64.000000 | 109.303243 | 134.078420 | 85.132061 | 129.300000 | 16.000000 |
| 125.645956 | 110.771213 | 67.000000 | 118.208110 | 143.038534 | 93.382666 | 133.300000 | 17.000000 |
| 88.724601 | 73.500043 | 57.300000 | 81.137522 | 106.023118 | 56.252928 | 85.300000 | 18.000000 |
| 123.324973 | 105.482219 | 66.000000 | 110.259551 | 140.076411 | 91.598778 | 112.300000 | 19.000000 |

## Accessing the Data in Document Output Objects Directly

You have learned that you can view data differently, depending on the template that you use. You could even run the previous program and use the ODS OUTPUT destination to capture the data in a data set. However, there is another way to directly view data stored in a document using the SASEDOC libname engine.

The SASEDOC libname engine is used in conjunction with the libname statement. You simply set up a new library name using the SASEDOC engine and specify the path to a folder in an ODS document. After that, all of the output objects in that folder will be accessible as data sets under the given library name. Let's look at an example. We'll use the graph path from the last example (note that we must include the document location at the beginning and remove the output object name from the end).

```
LIBNAME mylib SASEDOC
'work.mydoc\Reg#1\MODEL1#1\ObswiseStats#1\Weight#1';
```

Now that we have a libname setup, we can use that in whatever procedure we want.

```
ODS HTML;

PROC PRINT DATA=mylib.fitplot(DOC_SEQNO=1);
RUN;

ODS HTML CLOSE;
```

We also specified the DOC_SEQNO= option above. It isn't needed for this case since we want the object with sequence number 1, but if you wanted a different object that only varied by sequence number, this is how you would specify it. Figure 8.8 shows the output.

Figure 8.8: Accessing data using the SASEDOC libname engine

| Obs | UpperCLMean | LowerCLMean | _INDEPVAR1 | PredictedValue | UpperCL | LowerCL | DepVar | Observation |
|---|---|---|---|---|---|---|---|---|
| 1 | 135.071 | 116.942 | 69.000 | 126.006 | 151.387 | 100.646 | 112.500 | 1.000 |
| 2 | 85.630 | 68.907 | 56.500 | 77.268 | 102.386 | 52.150 | 84.000 | 2.000 |
| 3 | 117.869 | 105.260 | 65.300 | 111.560 | 136.094 | 87.066 | 98.000 | 3.000 |
| 4 | 107.269 | 96.375 | 62.800 | 101.822 | 126.138 | 77.526 | 102.500 | 4.000 |
| 5 | 110.141 | 98.982 | 63.500 | 104.562 | 128.895 | 80.228 | 102.500 | 5.000 |
| 6 | 88.108 | 72.667 | 57.300 | 80.388 | 105.299 | 55.476 | 83.000 | 6.000 |
| 7 | 96.231 | 84.040 | 59.800 | 90.135 | 114.592 | 65.678 | 84.500 | 7.000 |
| 8 | 106.099 | 95.226 | 62.500 | 100.662 | 124.964 | 76.361 | 112.500 | 8.000 |
| 9 | 106.099 | 95.226 | 62.500 | 100.662 | 124.964 | 76.361 | 84.000 | 9.000 |
| 10 | 93.552 | 80.479 | 59.000 | 87.016 | 111.587 | 62.445 | 99.500 | 10.000 |
| 11 | 79.182 | 43.804 | 51.300 | 56.993 | 84.103 | 29.883 | 50.500 | 11.000 |
| 12 | 113.520 | 101.842 | 64.300 | 107.681 | 132.075 | 83.286 | 90.000 | 12.000 |
| 13 | 85.017 | 67.960 | 56.300 | 76.488 | 101.662 | 51.315 | 77.000 | 13.000 |
| 14 | 123.335 | 109.182 | 66.500 | 116.259 | 140.978 | 91.539 | 112.000 | 14.000 |
| 15 | 149.545 | 125.861 | 72.000 | 137.703 | 164.184 | 111.223 | 150.000 | 15.000 |
| 16 | 115.690 | 103.571 | 64.800 | 109.630 | 134.078 | 85.182 | 128.000 | 16.000 |
| 17 | 125.645 | 110.771 | 67.000 | 118.208 | 143.034 | 93.383 | 133.000 | 17.000 |
| 18 | 88.755 | 73.600 | 57.500 | 81.167 | 106.032 | 56.303 | 85.000 | 18.000 |
| 19 | 123.335 | 109.182 | 66.500 | 116.259 | 140.978 | 91.539 | 112.000 | 19.000 |

## Inserting Plain Text Objects into a Document

Normally objects are entered into an ODS document using SAS procedures, but there is another way using PROC DOCUMENT's IMPORT TO statement. The IMPORT TO statement takes a TEXTFILE= option which accepts either a filename or a fileref. This text file is then imported into the document and can be replayed just like any other output object. Here is an example. First we need a text file to import. We will save the following in a file.

> A person who never made a mistake never tried anything new.
> -- Albert Einstein

Now we can import this text file into a document as follows.

```
PROC DOCUMENT NAME=mydoc(WRITE);
IMPORT TEXTFILE='einstein.txt' TO einstein;
RUN;
```

If we list the contents of the document, we will see the new object.

