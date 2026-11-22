During the course of the execution of the program, month value is accepted. Within the switch structure, the value of month is checked against 1, 3, 5, 7, 8, 10, 12 in a serial manner. If the value of the expression matches with any of these then the variable days is assigned 31. This segment of the switch structure is equivalent to the following if statement:

```
if ( (month == 1) || (month == 3) || (month == 5) || (month == 7) || (month == 8)
|| (month == 10) || (month == 12))
days = 31;
```

Similarly, if the value of the expression matches with any of the values 4, 6, 9 and 11 then days is assigned 30. This segment of the switch structure is equivalent to the following if statement:

```
if ( (month == 4) || (month == 6) || (month == 9) || (month == 11))
days = 31;
```

If the value of the expression is 2 then days is assigned 28. If none of the labels match with the value of the expression then the default option is executed. After each of the above cases, the control is transferred to the statement after the closing brace of the switch statement.

# 5.6.1 nested switch Statement

On the lines of if statement and its variations, even switch statements also can be nested, if required. The following program makes use of this fact. Suppose there are two departments, namely sales and production. Sales department is denoted by the numeric code 1 and production department is denoted by the numeric code 2, and both of these departments have employees with two designations: Manager and Assistant Manager. We will denote Manager by numeric code 1 and Assistant Manager by numeric code 2 for ease of programming.

| Dept | Code | Designation | Code |
|---|---|---|---|
| Sales | 1 | Manager | 1 |
| Production | 2 | Assistant Manager | 2 |

The program is to accept dept_code and dsg_code as inputs, and display the corresponding department name and designation name.

# Program 5.14 To Illustrate Nesting of switch Statements

```
#include <iostream.h>
int main(void)
{
    int dept, dsg;
    cout << "Enter dept code" << endl;
    cin >> dept;
    cout << "Enter dsg code " << endl;
    cin >> dsg;
    switch(dept)
    {
    case 1: switch(dsg)
```