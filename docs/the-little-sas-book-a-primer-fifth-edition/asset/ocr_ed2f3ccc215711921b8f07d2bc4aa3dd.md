# ### 5.3 Creating SAS Data Sets from Procedure Output

![](bbox=[0.15, 0.22, 0.28, 0.3])

Sometimes you may want to put the results from a procedure into a SAS data set. Once the results are in a data set, you can merge them with another data set, compute new variables based on the results, or use the results as input for other procedures. Some procedures have OUTPUT statements, or OUT= options, allowing you to save the results as a SAS data set. But with ODS you can save almost any part of procedure output as a SAS data set by sending it to the OUTPUT destination. First you use an ODS TRACE statement (discussed in the previous section) to determine the name of the output object you want. Then you use an ODS OUTPUT statement to send that object to the OUTPUT destination.

# **ODS OUTPUT statement**

Here is the general form of a basic ODS OUTPUT statement:

```
ODS OUTPUT *output-object* = *new-data-set*;
```

where *output-object* is the name, label, or path of the piece of output you want to save, and *new-data-set* is the name of the SAS data set you want to create.

The ODS OUTPUT statement does not belong to either a DATA or PROC step, but you need to be careful where you put it in your program. The ODS OUTPUT statement opens a SAS data set and waits for the correct procedure output. The data set remains open until the next encounter with the end of a PROC step. Because the ODS OUTPUT statement executes immediately, it will apply to whatever PROC is currently being processed, or it will apply to the next PROC if there is not a current PROC. To ensure that you get the correct output, we recommend that you put the ODS OUTPUT statement after your PROC statement, and before the next PROC, DATA, or RUN statement.

# **Example**

Here again are data about varieties of garden tomatoes. Each line of data includes the name of the variety, its color (*red* or *yellow*), the number of days from planting to harvest, and the weight (in pounds) of a typical tomato. Each line of data includes two varieties.

```
Big Zac,  red, 80, 5, Delicious,  red, 80, 3
Dinner Plate,  red, 90, 2, Golath,  red, 85, 1.5
Mega Tom,  red, 80, 2, Mortgage Lifter,  red, 85, 2
Big Rainbow,  yellow, 90, 1.5, Pineapple,  yellow, 85, 2
```

The following program creates a data set named **GIANT**, and then traces PROC TABULATE using ODS TRACE ON and ODS TRACE OFF statements:

```
DATA giant;
   INFILE 'c:\\MyRawData\\GiantTom.dat' DSD;
   INPUT Name :$15. Color $ Days Weight @;
RUN;
ODS TRACE ON;
PROC TABULATE DATA = giant;
   CLASS Color;
   VAR Days Weight;
   TABLE Color ALL, (Days Weight) * MEAN;
RUN;
ODS TRACE OFF;
```