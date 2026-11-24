```
Test data
IF data are okay
Calculate BMI
Print message indicating status
ELSE
Print "Invalid data; weight and height must be positive."
```

Which of these steps require expansion? Get data, Test data, and Print message indicating status all require multiple statements to solve their particular subproblem. By contrast, we can translate Print "Invalid data; ..." directly into a C++ output statement. What about the step Calculate BMI? We can write it as a single C++ statement, but there's another level of detail that we must fill in—the actual formula to be used. Because the formula is at a lower level of detail than the rest of the main module, we choose to expand Calculate BMI as a Level 1 module.

```
# Get Data
# Level 1

Prompt for weight
Read weight
Prompt for height
Read height
```

```
# Test Data

IF weight < 0 OR height < 0
Set dataAreOk to false
ELSE
Set dataAreOk to true
```

```
# Calculate BMI

Set bodyMassIndex to weight * 703 / (height * height)
Print Message Indicating Status
```