manipulated using the OBANOTE statement.

# Output 7.18: Hiding a Note

![](bbox=[0.02, 0.06, 0.45, 0.35])

The main point of this section is that while ODS TEXT= is fine for sending notes to the document while the program runs, the NOTE statement lets you record your ideas after the program has run, and without having to re-run the original analysis.

One noteworthy aspect of this data is that there seems to be an outlier car that can travel nearly 70 miles to the gallon. Program 7.21 shows you how to make a note of this fact. At the time this book is being written, the price of gas in the US is $4 per gallon. Interest in high mileage is peaking!

```
Program 7.21: Inserting Your Own Notes
ods html file="program7_21.html";
proc document name=mylib new;
   dir uncatenate\mpg\highway#1;
   note iwanthiscar "Apparently there is a car that
   gets 66 miles to the gallor" /before=extreobs;
   note iwanthis "Need to come back to investigate further. Outlier, or money saver?" /after=iwanthiscar#1;
   replay;
   run;
   quit;
   ods html close;
```

This program, in addition to demonstrating notes, is a good opportunity to remember how sequence numbers work for notes. If you are creating a new note, you cannot use a sequence number. If you do, SAS issues an error message iwanthis#1 is an invalid path. In order to create a new note, you need to do so without a sequence number. Once the new note is inserted into the directory, you can use its path as a positioning argument, in the same way as with any other path.

It was not necessary to create both notes with the same name. The author did this to avoid having too many different names for text notes sprinkled throughout the document. However, the pathname of the note is required.

The replay of the relevant part of the document is shown as Output 7.19.

# Output 7.19: Extreme Observations with a Comment