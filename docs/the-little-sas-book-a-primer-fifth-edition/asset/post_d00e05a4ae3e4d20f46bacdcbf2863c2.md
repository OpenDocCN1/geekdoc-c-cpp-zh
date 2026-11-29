
This program creates a macro variable named `&SUMVAR` which, when used with the prefix `Sale`, determines which variable will be summarized. When the macro variable has the value `Quantity`, as in this example, then the variable in the `VAR` statement of the `PROC MEANS` becomes `SaleQuantity`. The `&SUMVAR` macro variable also appears in the `TITLE` statement.

```sas
%LET SumVar = Quantity;

* Read the data and subset with a macro variable;
DATA flowersales;
   INFILE 'c:\MyRawData\TropicalFlowers.dat';
   INPUT CustomerID $4. @6 SaleDate MMDDYY10. @17 Variety $9.
         SaleQuantity SaleAmount;
RUN;
* Create RTF file with today's date in the file name;
ODS RTF FILE='c:\MyRTFFiles\FlowerSales_&SYSDATE..rtf';
* Summarize the sales for the selected variable;
PROC MEANS DATA = flowersales SUM MIN MAX MAXDEC=0;
   VAR Sale&SumVar;
   CLASS Variety;
   TITLE "Summary of Sales &SumVar by Variety";
RUN;
* Close the RTF file;
ODS RTF CLOSE;
```

The program creates an RTF file, and the name of the file depends on the date the SAS job or session begins. If the session begins on October 25, 2013, then the filename will be `FlowerSales_25OCT2013.rtf`. Notice that there are two periods in the file specification in the `ODS RTF` statement. The first period signals the end of the macro variable name `&SYSDATE`, while the second period becomes part of the filename. Here is what the RTF file looks like opened in Microsoft Word.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_231_0.png)

## 7.4 Creating Modular Code with Macros

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_232_0.png)

Anytime you find yourself writing the same or similar SAS statements over and over, you should consider using a macro. A macro lets you package a piece of bug-free code and use it repeatedly within a single SAS program or in many SAS programs.

You can think of a macro as a kind of sandwich. The `%MACRO` and `%MEND` statements are like two slices of bread. Between those slices you can put any statements you want. The general form of a macro is

```
%MACRO macro-name;
macro-text
%MEND macro-name;
```

The `%MACRO` statement tells SAS that this is the beginning of a macro, while `%MEND` marks the end. `Macro-name` is a name you make up, and can be up to 32 characters in length, start with a letter or underscore, and contain only letters, numerals, and underscores. The `macro-name` in the `MEND` statement is optional, but your macros will be easier to debug and maintain if you include it. That way there's no question which `%MACRO` statement goes with which `%MEND`. `Macro-text` (also called a macro definition) is a set of SAS statements.

### Invoking a macro

After you have defined a macro, you can invoke it by adding the percent sign prefix to its name like this:

```
%macro-name
```

A semicolon is not required when invoking a macro, though adding one generally does no harm.

### Example

Using the data from the previous section, this example creates a simple macro. The data include customer ID, date of sale, variety of flower, sale quantity, and sale amount.

```
240W 02-07-2012 Ginger 120 960
240W 02-10-2012 Protea 180 1710
356W 02-10-2012 Heliconia 60 720
318R 02-14-2012 Gingerarium 300 10,900
188R 02-16-2012 Ginger 94 192
188R 02-18-2012 Anthurium 24 96
240W 02-21-2012 Heliconia 48 600
240W 02-27-2012 Protea 48 456
356W 02-29-2012 Ginger 240 1980
```

The following program creates a macro named `%SAMPLE` to sort the data by `SaleQuantity` and print the five observations with the largest sales. Then the program reads the data in a standard `DATA` step, and invokes the macro.

```sas
* Macro to print 5 largest sales;
%MACRO sample;
    PROC SORT DATA = flowersales;
        BY DESCENDING SaleQuantity;
    RUN;
    PROC PRINT DATA = flowersales (OBS = 5);
        FORMAT SaleDate WORDDATE18. SaleAmount DOLLAR7.;
        TITLE 'Five Largest Sales by Quantity';
    RUN;
%MEND sample;

* Read the flower sales data;
DATA flowersales;
    INFILE 'c:\MyRawData\TropicalFlowers.dat';
    INPUT CustomerID $4. @6 SaleDate MMDDYY10. @17 Variety $9.
        SaleQuantity SaleAmount;
RUN;

* Invoke the macro;
%sample
```

Here is the output:

### Five Largest Sales by Quantity

| Obs | CustomerID | SaleDate | Variety | SaleQuantity | SaleAmount |
|---|---|---|---|---|---|
| 1 | 356W | February 15, 2012 | Anthurium | 300 | $1,050 |
| 2 | 356W | February 29, 2012 | Ginger | 240 | $1,980 |
| 3 | 240W | February 10, 2012 | Protea | 180 | $1,710 |
| 4 | 240W | February 7, 2012 | Ginger | 120 | $960 |
| 5 | 356W | February 10, 2012 | Heliconia | 60 | $720 |

This macro is fairly limited because it does the same thing every time. To increase the flexibility of macros, combine them with `%LET` statements or add parameters as described in the next section.

**Macro autocall libraries** The macros in this book are defined and invoked inside a single program, but you can also store macros in a central location, called an autocall library. Macros in a library can be shared by programs and programmers. Basically you save your macros as files in a directory or as members of a partitioned data set (depending on your operating environment), and use the `MAUTOSOURCE` and `SASAUTOS=` system options to tell SAS where to look for macros. Then you can invoke a macro even though the original macro does not appear in your program. For more information see the SAS Help and Documentation.

## 7.5 Adding Parameters to Macros

Macros can save you a lot of trouble, allowing you to write a set of statements once and then use them over and over. However, you usually don't want to repeat exactly the same statements. You may want the same report, but for a different data set, or product, or patient. Parameters allow you to do this.

Parameters are macro variables whose value you set when you invoke a macro. The simplest macros, like the macro in the previous section, have no parameters. To add parameters to a macro, you simply list the macro-variable names between parentheses in the `%MACRO` statement. Here is one of the possible forms of the parameter-list:

```
%MACRO macro-name (parameter-1 = , parameter-2 = , ... parameter-n=);
%MEND macro-name;
```

For example, a macro named `%QUARTERLYREPORT` might start like this:

```
%MACRO quarterlyreport (quarter, salesrep);
```

This macro has two parameters: `&QUARTER` and `&SALESREP`. You could invoke the macro with this statement:

```
%quarterlyreport(quarter=3, salesrep=Smith)
```

The SAS macro processor would replace each occurrence of the macro variable `&QUARTER` with the value `3`, and would substitute `Smith` for `&SALESREP`.

**Example** Using the tropical flower data again, suppose the grower often needs a report showing sales to an individual customer. The following program defines a macro that lets the grower select sales for a single customer and then sort the results. As before, the data contain the customer ID, date of sale, variety of flower, sale quantity, and sale amount.

| ID | Date | Variety | Quantity | Amount |
|---|---|---|---|---|
| 240W | 02-07-2012 | Ginger | 120 | 960 |
| 240W | 02-10-2012 | Protea | 180 | 1710 |
| 356W | 02-10-2012 | Heliconia | 60 | 720 |
| 356W | 02-15-2012 | Anthurium | 300 | 1050 |
| 188R | 02-16-2012 | Ginger | 24 | 192 |
| 188R | 02-16-2012 | Anthurium | 28 | 96 |
| 240W | 02-24-2012 | Protea | 48 | 600 |
| 240W | 02-27-2012 | Protea | 48 | 456 |
| 356W | 02-29-2012 | Ginger | 240 | 1980 |

The following program defines a macro named `%SELECT`, and then invokes the macro twice. This macro sorts and prints the `FlowerSales` data, using parameters to create two macro variables named `&Customer` and `&SortVar`.

```sas
* Macro with parameters;
%macro select(customer=,sortvar=);
PROC SORT DATA = flowersales OUT = salesout;
BY &sortvar.;
WHERE CustomerID = "&customer";
RUN;
PROC PRINT DATA = salesout;
FORMAT SaleDate WORDDATE18. SaleAmount DOLLAR7.;
TITLE1 "Orders for Customer Number &customer";
TITLE2 "Sorted by &sortvar";
RUN;
%MEND select;
```

```sas
* Read the flower sales data;
DATA flowersales;
INFILE 'C:\MyRawData\TropicalFlowers.dat';
INPUT CustomerID $4. @6 SaleDate MMDDYY10. @17 Variety $9.
SaleQuantity SaleAmount;
RUN;
```

```sas
* Invoke the macro;
%select(customer = 356W, sortvar = SaleQuantity)
%select(customer = 240W, sortvar = Variety)
```

Here is the output:

### Orders for Customer Number 356W
Sorted by SaleQuantity

| Obs | CustomerID | SaleDate | Variety | SaleQuantity | SaleAmount |
|---|---|---|---|---|---|
| 1 | 356W | February 10, 2012 | Heliconia | 60 | $720 |
| 2 | 356W | February 29, 2012 | Ginger | 240 | $1,980 |
| 3 | 356W | February 15, 2012 | Anthurium | 300 | $1,050 |

### Orders for Customer Number 240W
Sorted by Variety

| Obs | CustomerID | SaleDate | Variety | SaleQuantity | SaleAmount |
|---|---|---|---|---|---|
| 1 | 240W | February 7, 2012 | Ginger | 120 | $960 |
| 2 | 240W | February 21, 2012 | Heliconia | 48 | $600 |
| 3 | 240W | February 10, 2012 | Protea | 180 | $1,710 |
| 4 | 240W | February 27, 2012 | Protea | 48 | $456 |
