
## 11
### Debugging Your SAS Programs

This is what the CSV file, golfinfo.csv, looks like if you open it in a simple editor such as Microsoft Notepad:

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_309_0.png)

If you open the same file, golfinfo.csv, using Microsoft Excel, this is what you see:

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_309_1.png)

The following program creates an HTML file, golfinfo.html,[^4] of the GOLF data, this time using the NOOBS option on the PROC PRINT statement to eliminate the Obs column:

```sas
LIBNAME travel 'c:\MySASLib';
ODS HTML FILE='c:\MyHTMLFiles\golfinfo.html';
PROC PRINT DATA = travel.golf NOOBS;
   TITLE 'Golf Course Information';
RUN;
ODS HTML CLOSE;
```

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_309_2.png)

This is what the HTML file looks like when you open it in Microsoft Excel. You can see that although the data are the same as in the CSV file, the HTML file also includes the title and the default HTML styling.

[^4]: If you want the HTML file to be automatically recognized as a Microsoft Excel file, then give the file the .xls extension instead of the .html extension.

> “Problems that go away by themselves come back by themselves.”
> Marcy E. Davis
> From *The Official Explanations* by Paul Dickson. Copyright 1980 by Delacorte Press. Reprinted by permission of the publisher.

- 11.1 Writing SAS Programs That Work
- 11.2 Fixing Programs That Don't Work
- 11.3 Searching for the Missing Semicolon
- 11.4 Note: INPUT Statement Reached Past the End of a Line
- 11.5 Note: Lost Card
- 11.6 Note: Invalid Data
- 11.7 Note: Missing Values Were Generated
- 11.8 Note: Numeric Values Have Been Converted to Character (or Vice Versa)
- 11.9 DATA Step Produces Wrong Results but No Error Message
- 11.10 Error: Invalid Option, Error: The Option Is Not Recognized, or Error: Statement Is Not Valid
- 11.11 Note: Variable Is Uninitialized or Error: Variable Not Found
- 11.12 SAS Truncates a Character Variable
- 11.13 SAS Stops in the Middle of a Program
- 11.14 SAS Runs Out of Memory or Disk Space

### 11.1 Writing SAS Programs That Work

It’s not always easy to write a program that works the first time you run it. Even experienced SAS programmers will tell you it’s a delightful surprise when their programs run on the first try. The longer and more complicated the program, the more likely it is to have syntax or logic errors. But don’t despair, there are a few guidelines you can follow that can make your programs run correctly sooner and help you discover errors more easily.

**Make programs easy to read** One simple thing you can do is develop the habit of writing programs in a neat and consistent manner. Programs that are easy to read are easier to debug and will save you time in the long run. The following are suggestions on how to write your programs:

- Put only one SAS statement on a line. SAS allows you to put as many statements on a line as you wish, which may save some space in your program, but the saved space is rarely worth the sacrifice in readability.
- Use indentation to show the different parts of the program. Indent all statements within the DATA and PROC steps. This way you can tell at a glance how many DATA and PROC steps there are in a program and which statement belongs to which step. It’s also helpful to further indent any statements between a DO statement and its END statement.
- Use comment statements generously to document your programs. This takes some discipline but is important, especially if anyone else is likely to read or use your program. Everyone has a different programming style, and it is often impossible to figure out what someone else’s program is doing and why. Comment statements take the mystery out of the program.

**Test each part of the program** You can increase your programming efficiency tremendously by making sure each part of your program is working before moving on to write the next part. If you were building a house, you would make sure the foundation was level and square before putting up the walls. You would test the plumbing before finishing the bathroom. You are required to have each stage of the house inspected before moving on to the next. The same should be done for your SAS program. But you don’t have to wait for the inspector to come out; you can do it yourself.

If you are reading data from a file, use Viewtable or PROC PRINT to check the SAS data set at least once to make sure it is correct before moving on. Sometimes, even though there are no errors or even suspicious notes in your SAS log, the SAS data set is not correct. This could happen because SAS did not read the data the way you imagined (after all it does what you say, not what you’re thinking) or because the data had some peculiarities you did not realize. For example, a researcher who received two data files from Taiwan wanted to merge them together by date. She could not figure out why they refused to merge correctly until she printed both data sets and realized one of the files used Taiwanese dates, which are offset by 11 years.

It’s a good habit to look at all the SAS data sets you create in a program at least once to make sure they are correct. As with reading raw data files, sometimes merging and setting data sets can produce the wrong result even though there were no error messages. So when in doubt, use Viewtable or PROC PRINT.

**Test programs with small data sets**

Sometimes it’s not practical to test your program with your entire data set. If your data files are very large, you may not want to print all the data and it may take a long time for your programs to run. In these cases, you can test your program with a subset of your data.

If you are reading data from a file, you can use the OBS= option in the INFILE statement to tell SAS to stop reading when it gets to that line in the file. This way you can read only the first 50 or 100 lines of data or however many it takes to get a good representation of your data. The following statement will read only the first 100 lines of the raw data file Mydata.dat:

```sas
INFILE 'Mydata.dat' OBS = 100;
```

You can also use the FIRSTOBS= option to start reading from the middle of the data file. So, if the first 100 data lines are not a good representation of your data but 101 through 200 are, you can use the following statement to read just those lines:

```sas
INFILE 'Mydata.dat' FIRSTOBS = 101 OBS = 200;
```

Here FIRSTOBS= and OBS= relate to the records of raw data in the file. These do not necessarily correspond to the observations in the SAS data set created. If, for example, you are reading two records for each observation, then you would need to read 200 records to get 100 observations.

If you are reading a SAS data set instead of a raw data file, you can use the OBS= and FIRSTOBS= data set options in the SET, MERGE, or UPDATE statements.[^1] This controls which observations are processed in the DATA step. For example, the following DATA step will read the first 50 observations in the CAT5 data set. Note that when reading SAS data sets, OBS= and FIRSTOBS= truly do correspond to the observations and not to data lines:

```sas
DATA sampleofcats;
  SET cats (OBS = 50);
```

[^1]: Data set options are discussed in section 6.11.

**Test with representative data**

Using OBS= and FIRSTOBS= is an easy way to test your programs, but sometimes it is difficult to get a good representation of your data this way. You may need to create a small test data set by extracting representative parts of the larger data set. Or you may want to make up representative data for testing purposes. Making up data has the advantage that you can simplify the data and make sure you have every possible combination of values to test.

Sometimes you may want to make up data and write a small program just to test one aspect of your larger program. This can be extremely useful for narrowing down possible sources of error in a large, complicated program.

**Syntax sensitive editors**

Both the SAS windowing environment and Enterprise Guide have editors that color code your program as you write it. SAS keywords appear in one color, variables in another. All text within quotation marks appears in the same color, so it is immediately obvious when you forget to close your quotation marks. Similarly, missing semicolons are much easier to discover because the colors in your program are not right. Catching errors as you type them can be a real time saver.
