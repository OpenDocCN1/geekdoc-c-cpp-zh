# Output 9.4 Subsetted Data of Work.StressTest

| Obs | ID | Name | RestHR | MaxHR | RecHR | TimeMin | TimeSec | Tolerance | TotalTime |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | 12 | 38 | D | 758 |
| 2 | 2539 | LaMance, K | 75 | 168 | 141 | 11 | 46 | D | 706 |
| 3 | 2552 | Roberson, P | 69 | 158 | 139 | 15 | 41 | D | 941 |
| 4 | 2572 | Oberon, M | 74 | 177 | 138 | 12 | 11 | D | 731 |
| 5 | 2574 | Peterson, V | 80 | 164 | 137 | 14 | 9 | D | 849 |
| 6 | 2584 | Takahashi, Y | 76 | 163 | 135 | 16 | 7 | D | 967 |

# Categorizing Values

Suppose you want to create a variable that categorizes the length of time that a subject spends on the treadmill during a stress test. This new variable, TestLength, is based on the value of the existing variable TotalTime. The value of TestLength is assigned conditionally:

| Value for TotalTime | Resulting Value for TestLength |
|---|---|
| greater than 800 | Long |
| 750 - 800 | Normal |
| less than 750 | Short |

To perform an action conditionally, use an IF-THEN statement. The IF-THEN statement executes a SAS statement when the condition in the IF clause is true.

```
Syntax, IF-THEN statement:
IF expression THEN statement;
• expression is any valid SAS expression.
• statement is any executable SAS statement.
```

# Example: IF-THEN Statement

To assign the value Long to the variable TestLength when the value of TotalTime is greater than 800, add the following IF-THEN statement to your DATA step.

```
data work.stresstest;
set cert.tests;
TotalTime=(timein*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
if totaltime>800 then TestLength='Long';
run;
```

SAS executes the assignment statement only when the condition (TotalTime>800) is true. If the condition is false, the value of TestLength is missing.