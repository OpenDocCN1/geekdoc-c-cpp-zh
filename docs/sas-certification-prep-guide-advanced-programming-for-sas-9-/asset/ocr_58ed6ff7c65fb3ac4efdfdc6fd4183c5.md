# Character Data, No Compression

The following program creates the SAS data set Retail.Customers, which contains character data and is uncompressed. The second DATA step reads the uncompressed data file.

```
data retail.customers(compress=no);
   infile flat2;
   input Customer_Country $40.
         Customer_Gender $1.
         Customer_Name $40.
         Customer_FirstName $20.
         Customer_LastName $30.
         Customer_Age_Group $12.
         Customer_Type $40.
         Customer_Group $40.
         Customer_Address $45.
         Street_Number $8.
   ;
run;

data_null_;
set retail.customers;
run;
```

# Character Data, BINARY Compression

The following program creates the SAS data set Retail.Customers_binary, which contains character data and uses BINARY compression. The second DATA step reads the compressed data file.

```
data retail.customers_binary(compress=binary);
   infile flat2;
   input Customer_Country $40.
         Customer_Gender $1.
         Customer_Name $40.
         Customer_FirstName $20.
         Customer_LastName $30.
         Customer_Age_Group $12.
         Customer_Type $40.
         Customer_Group $40.
         Customer_Address $45.
         Street_Number $8.
   ;
run;

data_null_;
set retail.customers_binary;
run;
```