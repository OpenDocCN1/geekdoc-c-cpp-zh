

```
data view=company.newdata;
describe;
run;
```

Now look at using DATA step views.

## Creating and Referencing a SAS DATA Step View

In order to use DATA step views successfully, you need to understand what happens when you create and reference one.

When you create a DATA step view,

- the DATA step is partially compiled
- the intermediate code is stored in the specified SAS library with a member type of VIEW.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_771_0.png)

You reference a DATA step view in the same way that you reference a data file. When you reference the view in a subsequent DATA or PROC step,

- the compiler resolves the intermediate code and generates executable code for the host environment
- the generated code is executed as the DATA or PROC step requests observations.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_771_1.png)

You can use a DATA step view as you would use any other SAS data set, with the exception that you cannot write to the view except under very specific circumstances. Also, you should keep in mind that a SAS data view reads from its source files each time it is used, so if the data that it is accessing changes, the view will change also. Likewise, if the structure of the data that a view accesses changes, you will probably need to alter the view in order to account for this change.

Note: In SAS 9.1, the OBSUBF= data set option enables you to specify how many observations to read at one time from the source data for the DATA step view. The default size of the view buffer is 32K, which means that the number of observations that can be read into the view buffer at one time depends on the observation length.

If the observation length is larger than 32K, then only one observation can be read into the buffer at a time.

Remember that although data views conserve data storage space, processing them can require more resources than processing a data file. Look at a few situations where using a data view can adversely affect processing efficiency.

### Referencing a Data View Multiple Times in One Program

SAS executes a view each time it is referenced, even within one program. Therefore, if data is used many times in one program, it is more efficient to create and reference a temporary SAS data file than to create and reference a view.

### Example

Instead of referencing a data view in each step in the program, you could add a DATA step to the beginning of the program to create a temporary data file and read the data view into it. Then you could reference the temporary data set in each of the subsequent steps. By referencing the temporary data file rather than the data view in each of the PROC steps, you enable SAS to execute the data view only once instead of three times.

There are other reasons why extracting data to a temporary data file is a good idea. Suppose you submit this code and it takes a long time to run. If someone changes the flat file while your code is running, you will have inconsistent results unless you have created a SAS data file before submitting the PROC PRINT, PROC FREQ, and PROC MEANS steps, and you use the data file in your program.

### Making Multiple Passes through Data in a Data View

Expect a degradation in performance when you use a SAS data view with a procedure that requires multiple passes through the data. When multiple passes are requested, the view must build a cache, which is referred to as a spill file, that contains all generated observations. Then SAS reads the data in the spill file on each of the multiple passes through the data in order to ensure that subsequent passes read the same data that was read by previous passes.

For example, the UNIFORM option of the PRINT statement makes all the columns consistent from page to page by determining the longest value for a particular variable. In order to do this, SAS must make two passes through the data: one pass to find the longest value in the data, and one pass to print the data. If you use the UNIFORM option to print a data view, SAS creates a spill file as it generates observations from the view. Then SAS makes two passes through the observations that are in the spill file.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_772_0.png)

Note: Some statistical procedures pass through the data more than once.

## Creating Data Views on Unstable Data

Avoid creating views on files whose structures often change. If the view describes the structure of the raw data file, you need to make changes to the view each time the file changes.

For example, suppose you create a view that combines the data file Company.Roster with the data file Company.Demog. Roster contains the variables LastName and FirstName, and Company.Demog contains the variables LastName, Address, and Age, as shown below.

**Company.Roster**

| Variable | Type | Length |
|----------|------|--------|
| LastName | Character | 20 |
| FirstName | Character | 15 |

**Company.Demog**

| Variable | Type | Length |
|----------|------|--------|
| LastName | Character | 20 |
| Address | Character | 45 |
| Age | Numeric | 3 |

Suppose that both Company.Roster and Company.Demog are sorted by LastName. You could use a MERGE statement to combine these two data files into a view named Company.Roster_View, as shown below.

```
data company.roster_view/view=company.roster_view;
merge company.roster company.demog;
by lastname;
run;
```

Now suppose Company.Roster changes so that LastName is named Surname. Your data view must also be updated.

**Company.Roster**

| Variable | Type | Length |
|----------|------|--------|
| Surname | Character | 20 |
| FirstName | Character | 15 |

**Company.Demog**

| Variable | Type | Length |
|----------|------|--------|
| LastName | Character | 20 |
| Address | Character | 45 |
| Age | Numeric | 3 |

```
data roster_view/view=roster_view;
merge company.roster company.demog(rename=(LastName=Surname));
by lastname;
run;
```

If Company.Roster changed again so that Surname and FirstName were combined into one variable called FullName, the code for your data view would need additional changes. Although this is a simple example, you can see that a data view that is based on unstable data will require additional maintenance work.

## Comparative Example: Creating and Reading a SAS Data View

### Overview

Suppose you have two SAS data sets, Retail.Custview and Retail.Custdata, that have been created from the same raw data file. Retail.Custview is a DATA step view, and Retail.Custdata is a data file. You can use these two data sets to compare the disk space that is required for each as well as the resources that are used to read from each:

- Data View
- Data File

The following sample programs show each of these techniques. You can use these samples as models for creating benchmark programs in your own environment. Your results might vary depending on the structure of your data, your operating environment, and the resources that are available at your site. You can also view general recommendations for using SAS DATA step views.

### Programming Techniques

### Data View

This program reads data from a raw data file, creates a SAS DATA step view named Retail.Custview, and then reads from the new DATA step view. The first DATA step creates the data view Retail.Custview. The second DATA step reads from the DATA step view.

```
data retail.custview / view = retail.custview;
   infile flat;
   input @1   Customer_ID      12.
       @13  Country           $2.
       @15  Gender            $1.
       @16  Personal_ID       $15.
       @31  Customer_Name     $40.
       @71  Customer_FirstName $20.
       @91  Customer_LastName  $30.
      @121  Birth_Date        date9.
      @130  Customer_Address   $45.
      @175  Street_ID          12.
      @199  Street_Number      $8.
      @207  Customer_Type_ID   8.;
   run;
data null;
   set retail.custview;
   run;
```

### Data File

This program reads data from a raw data file, creates a SAS data named Retail.Custdata, and reads from the new SAS data file. The first DATA step creates the data file Retail.Custdata. The second DATA step reads from the data file.

```
data retail.custdata;
   infile file1;
   input @1
         Customer_ID 12.
         @13 Country $2.
         @15 Gender $1.
         @16 Personal_ID $15.
         @31 Customer_Name $40.
         @71 Customer_FirstName $20.
         @91 Customer_LastName $30.
         @121 Birth_Date date9.
         @130 Customer_Address $45.
         @175 Street_ID 12.
         @199 Street_Number $8.
         @207 Customer_Type_ID 8.;
run;
data null;
   set retail.custdata;
run;
```

### General Recommendations

- Create a SAS DATA step view to avoid storing a raw data file and a copy of that data in a SAS data file.
- Use a SAS DATA step view if the content, but not the structure, of the flat file is dynamic.
- Create a DATA step view to combine multiple SAS data sets with a merge or concatenate.
- Create a DATA step view to subset the data for frequently used subsets.

### Summary

## Reducing Data Storage Space for Character Variables

SAS stores character data as one character per byte. The default length for a character variable is 8 bytes. You can use the LENGTH statement to increase or reduce the length of a character variable. You can also use other coding techniques to reduce the space that is needed for storing your character data.

## Reducing Data Storage Space for Numeric Variables

SAS stores numeric data in floating-point representation. The default length for a numeric variable is 8 bytes. You can use a LENGTH statement to reduce the length of a numeric variable. Reading reduced-length numeric variables requires less I/O but more

