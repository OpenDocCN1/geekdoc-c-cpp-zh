to the workload of data imports. The SAS DATA step does not require any additional syntax or keywords in the data. It offers a wide range of delimiters and other formatting options commonly encountered in data files.

**Tip:** In the following examples, PROC SQL and the DATA step are used to create identical tables or data sets called *customer* in the SAS WORK library.

```
```
PROC SQL;
CREATE table customer
     (name char(25),
      address char(20),
      city char(10),
      phone num);

INSERT into customer
     VALUES ('John Smith', '123 West Link
             Road', 'Seattle',2068701453)
     VALUES('Jane Doe','999 Garden
             Boulevard','Miami',8134209143);

QUIT;
```
```

```
```
DATA customer;
   infile cards DLM = ',' DSD;
        Input name : $25.
              Address : $20.
              City : $10.
              phone
              ;
cards;
John Smith, 123 West Link Road, Seattle, 2068701453
Jane Doe, 999 Garden Boulevard, Miami, 8134209143
;
RUN;
```
```

Missing values can create some difficulties when using the PROC SQL INSERT statement. Notice in the next example that a set of quotes is required for the missing address in the first record and a period represents a missing phone number in the second record.

```
```
CREATE table customer
     (name char(25),
      address char(20),
      city char(10),
      phone num);
```
```