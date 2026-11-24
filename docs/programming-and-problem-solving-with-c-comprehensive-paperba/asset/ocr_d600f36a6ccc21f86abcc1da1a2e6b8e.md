# Problem-Solving Case Study

We have marked the files as In/out. Although we only read from the input file, it must be marked In/out because the reading pointer in the file changes during the reading process. Likewise, we only write to the output file, but the file itself is input to the module, which then changes the file's contents.

```
Print "Enter the name of the input file."
Read inFileName
Open inFile with inFileName
Print "Enter the name of the output file."
Read outFileName
Open outFile with outFileName
Write on outFile "Billing for clients on file " inFileName
```

# GetHourlyRate(Out: hourlyRate)

```
Print "Enter hourly rate."
Read hourlyRate
```

# ProcessClients(In/out: inFile, outFile; In: hourlyRate)

Module ProcessClients reads and processes all the bills. The loop is an end-of-file loop, so we need a priming read before the loop. We read the name before the loop and again at the end of each iteration of the loop. We then print the name as the first step in the loop body. We do not need to keep a running total of the charges, because we can calculate it given the total time and the hourly rate. We do, however, have to keep a count of the number of clients so that we can calculate the averages.

```
Set totalTime to 0
Set numberOfBills to 0
Get name
WHILE inFile
    Write name
    ProcessAClient
    Increment numberOfBills
    Get name
Print results
```

Before we continue with the decomposition, we need to think more about printing the bills. The client's name is written in last, first, middle format on the file. Is it okay to print the bills with the name still in this format? If so, the name can simply be kept as a string; it doesn't have to be broken up into first, last, and middle parts. There is nothing in the instructions that gives us any information about what the format of the name should be on the bill, so we call the customer. She says that any format is fine for the output. Thus modules GetName and WriteName do not need further decomposition.

# ProcessAClient(In/out: inFile, outFile, totalTime; In: hourlyWages)