modules GetName and WriteName do not need further decomposition.

# ProcessAClient(In/out: inFile, outFile, totalTme; In: hourlyWages)

# Level 2

The number of jobs follows the client address. This value can be used to control a loop that reads and sums hours and minutes. For calculating purposes, we would prefer to have the time in a form that can be multiplied by the hourly rate. We can convert the time either to a **float**, representing hours and the fraction of an hour, or to an **int**, representing minutes. For calculating the individual charges, it makes no difference which way we represent the time. In summing up the total time, however, it will be more accurate to add up a series of **int** values than **float** values. As we noted in Chapter 5, **float** values can have small errors in their least significant digits. The more of them we add up, the greater this total error will be. Thus we change the time to minutes, divide it by 3600 (the number of minutes in an hour), and multiply that value by the hourly rate. We'll also keep totalTime in minutes. We can convert the minutes back to hours and minutes before printing the final summary.

```
Set time to 0
Read numberOfJobs
Write "Number of jobs:" numberOfJobs
Get Address
Print Address
FOR count going from 1 through numberOfJobs
  Read hours
  Read minutes
  Set time to hours * 60 + minutes + time Write "Job", count, ": ", hours, "and",
  minutes, "minutes"
Set cost to totalTime / 60 * hourlyRate
Write "Amount of bill: $" cost
Set totalTime to totalTime + time
```

The address is formatted in the file as it should be on the bill, so the address can just be written to the output file as it is read. Thus GetAddress and WriteAddress should be combined into one module.

# GetAndPrintAddress(In/out: inFile, outFile)

# Level 3

```
Read street line
```