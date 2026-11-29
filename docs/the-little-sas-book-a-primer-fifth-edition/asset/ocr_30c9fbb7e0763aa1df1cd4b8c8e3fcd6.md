In this example, the grower wants a program that will find the customer with the single largest order in dollars, and print all the orders for that customer.

```
* Read the raw data;
DATA flowersales;
INFILE "c:\MyRawData\TropicalFlowers.dat";
INPUT CustomerID $4. @6 SaleDate MMDDYY10. @17 Variety $9.
SaleQuantity SaleAmount;
PROC SORT DATA = flowersales;
BY DESCENDING SaleAmount;
RUN;
* Find biggest order and pass the customer id to a macro variable;
DATA _NULL_;
SET flowersales;
IF _N_ = 1 THEN CALL SYMPUT("selectedcustomer",CustomerID);
ELSE STOP;
RUN;
PROC PRINT DATA = flowersales;
WHERE CustomerID = "&selectedcustomer";
FORMAT SaleDate WORDATE18. SaleAmount DOLLAR7.;
TITLE "Customer &selectedcustomer Had the Single Largest Order";
RUN;
```

This program has a lot of steps, but each step is fairly simple. The first DATA step reads the data from the raw data file. Then PROC SORT sorts the data by descending SaleAmount. That way, the largest single order will be the first observation in the newly sorted data set.

The second DATA step then uses CALL SYMPUT to assign the value of the variable CustomerID to the macro variable &SELECTEDCUSTOMER when _N_ equals 1 (the first iteration of the DATA step). Since that is all we need from this DATA step, we can use the STOP statement to tell SAS to end this DATA step. The STOP statement is not necessary, but it is efficient because it prevents SAS from reading the remaining observations for no reason.

When SAS reaches the RUN statement, SAS knows that the DATA step has ended so SAS executes the DATA step. At this point the macro variable &SELECTEDCUSTOMER has the value 356W (the customer ID with the largest single order in dollars) and can be used in the PROC PRINT. The output looks like this:

# Customer 356W Had the Single Largest Order

<table><tr><td>Obs</td><td>CustomerID</td><td>SaleDate</td><td>Variety</td><td>SaleQuantity</td><td>SaleAmount</td></tr><tr><td>1</td><td>356W</td><td>February 29, 2012</td><td>Ginger</td><td>240</td><td>$1,980</td></tr><tr><td>3</td><td>356W</td><td>February 15, 2012</td><td>Anthurium</td><td>300</td><td>$1,050</td></tr><tr><td>5</td><td>356W</td><td>February 10, 2012</td><td>Heliconia</td><td>60</td><td>$720</td></tr></table>

For more information on CALL routines, see the SAS Help and Documentation.