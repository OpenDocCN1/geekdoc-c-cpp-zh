# # Lawn Care Company Billing

**PROBLEM:** A lawn care company has hired you to write a program to help with monthly billing. The company works for each client several times a month. Customers are billed by the number of hours spent on each job. The monthly record for a client consists of a sheet with the client's name, address, and a series of times in hours and minutes. Your program will read this information from a file, print a bill for each client, and output the monthly total and average of the time and charges for the company.

**INPUT:** A file contains a series of client records. Each client record begins with the customer's name and address. On the following line is a number indicating how many jobs were done for the client that month. Following that number is a series of times, one on each line, made up of a pair of integer values (hours and minutes). The name is written in last, first, middle format, with blanks separating the three parts. An address consists of a street address, a city, a state, and a ZIP code. The street address is on one line, and the city, state, and ZIP code are on the next line, separated by blanks. Here's an example of a client record:

```
Llewellyn Francis Gene
510834 West Elm Street
Cypress SD 58234
3
30
1 15
1 50
```

The input file name may change, so the user should be prompted to enter the input file name.

# ## OUTPUT

+   - **File:** A file made up of each client's bill, which contains a labeled echo-print of the input record, the total hours worked, and the payment amount. The output file name may change, so the user must be prompted to enter the output file's name. The file on which the output is based (the input file's name) must be written on the output file.
+   - **Screen:** A summary statement showing the monthly total of all charges and the average time and charges for the company.

# ## DISCUSSION

The processing takes place in two parts: producing the client's bill and calculating the summary statistics. The input file doesn't contain the number of records, so the processing must be based on reaching the end-of-file condition. What about the hourly rate? We should ask the user to input the hourly rate at the beginning of each run.

```
**Main** Level 0
Open files
IF files don't open properly
Print "Error opening files"
Quit
Get hourly rate
Process Cliente
Close files
```

```
OpenFiles(in/out: inFile, outFile) Level 1
```