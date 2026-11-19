# *4.22 (Financial application: payroll) Write a program that reads the following information and prints a payroll statement:

+   - Employee's name (e.g., Smith)
+   - Number of hours worked in a week (e.g., 10)
+   - Hourly pay rate (e.g., 9.75)
+   - Federal tax withholding rate (e.g., 20%)
+   - State tax withholding rate (e.g., 9%)

A sample run is shown below:

```
Enter employee's name: Smith [Enter]
Enter number of hours worked in a week: 10 [Enter]
Enter hourly pay rate: 9.75 [Enter]
Enter federal tax withholding rate: 0.20 [Enter]
Enter state tax withholding rate: 0.09 [Enter]

Employee Name: Smith
Hours Worked: 10.0
Pay Rate: $9.75
Gross Pay: $97.50
Deductions:
  Federal Withholding (20.0%): $19.5
  State Withholding (9.0%): $8.77
  Total Deduction: $28.27
Net Pay: $69.22
```

# *4.23 (Check SSN) Write a program that prompts the user to enter a Social Security number in the format ddd-dd-dddd, where d is a digit. Here are sample runs:

```
Enter a SSN: 232-23-5435 [Enter]
232-23-5435 is a valid social security number
```

```
Enter a SSN: 23-23-5435 [Enter]
23-23-5435 is an invalid social security number
```