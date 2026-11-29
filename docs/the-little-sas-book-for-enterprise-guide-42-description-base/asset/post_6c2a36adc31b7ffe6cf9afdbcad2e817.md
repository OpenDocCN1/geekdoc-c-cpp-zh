
- 2.4 Creating New SAS Data Tables in a Data Grid 174
- 2.5 Editing SAS Data Tables in a Data Grid 176
- 2.6 Inserting Computed Columns in a Data Grid 178
- 2.7 Importing Microsoft Excel Spreadsheets 180
- 2.8 Importing Delimited Raw Data 182
- 2.9 Importing Fixed-Column Raw Data 184
- 2.10 Exporting Data 186
- **Chapter 3** Changing the Way Data Values Are Displayed 189
- 3.1 Applying Standard Formats in a Data Grid 190
- 3.2 Applying Standard Formats in a Task 192
- 3.3 Defining Your Own Character Formats 194
- 3.4 Defining Your Own Numeric Formats 196
- 3.5 Applying User-Defined Formats 198
- **Chapter 4** Modifying Data Using the Query Builder 201
- 4.1 Introducing the Query Builder 202
- 4.2 Selecting Columns in a Query 204
- 4.3 Creating Columns Using Mathematical Operators 206
- 4.4 Creating Columns Using Functions 208
- 4.5 Selected Functions 210
- 4.6 Adding a Grand Total to a Data Table 212
- 4.7 Adding Subtotals to a Data Table 214
- 4.8 Creating Summary Data Tables in a Query 216
- 4.9 Recoding Values in a Query 218
- 4.10 Changing the Result Type of Queries 220
- **Chapter 5** Sorting and Filtering Data 223
- 5.1 Filtering Data in a Task 224
- 5.2 Using the Filter and Sort Task 226
- 5.3 Sorting Using the Sort Task 228
- 5.4 Sorting Data in a Query 230
- 5.5 Filtering Data in a Query 232
- 5.6 Creating Compound Filters in a Query 234
- 5.7 Creating a Filter with Advanced Expressions 236
- **Chapter 6** Combining Data Tables 239
- 6.1 Methods for Combining Tables 240
- 6.2 Appending Tables 242
- 6.3 Joining Tables 244
- 6.4 Setting the Properties of a Join 246
- **Chapter 7** Producing Simple List and Summary Reports 249
- 7.1 Creating Simple List Reports 250
- 7.2 Customizing Titles and Footnotes 252
- 7.3 Adding Groups to List Reports 254
- 7.4 Adding Totals to List Reports 256
- 7.5 Creating Frequency Reports 258
- 7.6 Creating Crosstabulations 260
- 7.7 Creating Simple Summary Reports 262
- 7.8 Creating Summary Data Sets in a Task 264
- 7.9 Creating Grouped Reports with User-Defined Formats 266
- **Chapter 8** Producing Complex Reports in Summary Tables 269
- 8.1 Creating Summary Tables with Frequencies 270
- 8.2 Adding Statistics to Summary Tables 272
- 8.3 Changing Heading Properties in Summary Tables 274
- 8.4 Changing Class Level Headings and Properties in Summary Tables 276
- 8.5 Changing Table Properties in Summary Tables 278
- 8.6 Changing Data Value Properties in Summary Tables 280
- **Chapter 9** Basic Statistical Analysis 283
- 9.1 Distribution Analysis 284
- 9.2 Summary Statistics 286
- 9.3 Table Analysis 288
- 9.4 Correlations 290
- 9.5 Linear Regression 292
- 9.6 Analysis of Variance 294
- **Chapter 10** Producing Graphs 297
- 10.1 Bar Charts 298
- 10.2 Pie Charts 300
- 10.3 Simple Line Plots 302
- 10.4 Multiple Line Plots by Group 304
- 10.5 Scatter Plots 306
- 10.6 Controlling the Axes 308
- **Chapter 11** Changing Result Styles and Formats 311
- 11.1 Changing the Result Format 312
- 11.2 Changing the Result Style 314
- 11.3 Customizing Styles Using the Style Manager 316
- 11.4 Combining Results into a Single Document 318
- 11.5 Adding Text, Images, and Headings to Reports 320
- 11.6 Exporting Results to a File 322
- **Chapter 12** Adding Flexibility with Prompts and Conditions 325
- 12.1 Creating Prompts for Data Values 326
- 12.2 Using Prompts in Query Filter Conditions 328
- 12.3 Creating Prompts for Variable Names 330
- 12.4 Using Prompts in Tasks 332
- 12.5 Using Prompts in SAS Programs 334
- 12.6 Creating Prompts for Text Values 336
- 12.7 Using Prompts in Project Conditions 338
- 12.8 Running Projects with Conditions 340
- **Appendix A** Data Used in This Book 343
- **Index** 361

## About SAS Enterprise Guide

For over three decades, SAS software has been used by programmers, analysts, and scientists to manipulate and analyze data. Today, SAS (pronounced sassy) is used around the world in 120 countries and at more than 45,000 sites. SAS users stay with SAS year after year because they know its broad flexibility and depth of functionality will enable them to get the work done. However, not everyone wants to write programs.

**What SAS Enterprise Guide is** SAS Enterprise Guide gives you access to the power of SAS via a point-and-click interface. SAS Enterprise Guide does not itself analyze data. Instead, SAS Enterprise Guide generates SAS programs. Every time you run a task in SAS Enterprise Guide, it writes a SAS program. The List Data task, for example, writes a PROC PRINT. The Summary Tables task writes a PROC TABULATE. There are over 80 such tasks offered within SAS Enterprise Guide. When you click **Run** in SAS Enterprise Guide, it submits the program to SAS. SAS runs the program, and then sends the results (such as reports, graphs, data tables, and SAS logs) back to SAS Enterprise Guide so that you can see them.

![](img/caa880643b9b1d677e94baf955919bde_11_0.png)

You don't have to be a programmer to use SAS Enterprise Guide, but, if you would like to see the SAS program that SAS Enterprise Guide writes for you, you can do that too. You can also edit the programs written by SAS Enterprise Guide, or open an empty Program window and write a SAS program from scratch using a syntax-sensitive editor similar to the one in Base SAS. Then you can run your SAS program, and view the SAS log and output. So, SAS Enterprise Guide meets the needs of programmers and non-programmers alike.

**What software you need** To run SAS Enterprise Guide, you need, of course, SAS Enterprise Guide software. SAS Enterprise Guide runs in only the Windows operating environment. Because SAS Enterprise Guide writes programs and submits them to SAS, you also need a machine on which Base SAS is installed. That machine is called a SAS server, and it may be the same machine where SAS Enterprise Guide is installed (in which case, it is called a local server) or it may be a separate machine (called a remote server). SAS runs in many operating environments and on many types of computers. Any computer running SAS can be a SAS server as long as you have access to that machine.

You may have more than one SAS server. For example, you might have SAS installed on both your desktop computer and on a mainframe computer. In that case, you can use SAS Enterprise Guide to run analyses on either computer. When you run a SAS program, you can specify which server you want to use. When you submit a task, it will run on the server where the data table is stored.

SAS has many different products. To run SAS Enterprise Guide, you need only a few. You must have Base SAS software installed on your SAS server. If you have a remote SAS server, you may need a product called SAS Integration Technologies. If you want to run statistical analyses, then you must also have SAS/STAT software. For running econometric time series analyses, you need SAS/ETS software. For graphics, you need SAS/GRAPH software. Except in special cases, you probably won't need SAS/ACCESS software. (See section 2.1 for more information about using SAS/ACCESS software with SAS Enterprise Guide.)

## Getting Help

We have tried to design this book to answer any questions you are likely to have. In addition, SAS Enterprise Guide has extensive built-in help (accessible via the Help menu). If you still have questions, you may want to contact SAS Technical Support. With some software companies, very little technical support is available, or the support is available but only for an extra charge—not so with SAS. All licensed SAS sites have access to SAS Technical Support.

There are several ways to contact SAS Technical Support, including via their Web site, support.sas.com, or via phone at (919) 677-8008. Before you contact SAS Technical Support you must know your site number and the version of SAS Enterprise Guide that you are running. To find these, start SAS Enterprise Guide and select **Help** ► **About SAS Enterprise Guide**. The About SAS Enterprise Guide window will open, displaying both the version of software and your site number.
