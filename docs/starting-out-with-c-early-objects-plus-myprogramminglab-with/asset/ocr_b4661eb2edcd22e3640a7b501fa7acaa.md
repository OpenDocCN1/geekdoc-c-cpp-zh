# Program 6-18 (continued)

```
60 /********************************************************************
61 * getOvertimePay *
62 * This function uses the hoursWorked value passed in *
63 * to compute and return an employee's overtime pay. *
64 *********************************************************************/
65 double getOvertimePay(double hoursWorked)
66 {
67 double overtimePay;
68 
69 if (hoursWorked > BASE_HOURS)
70 {
71 overtimePay = (hoursWorked - BASE_HOURS) * PAY_RATE * OT_MULTIPLIER;
72 }
73 else
74 overtimePay = 0.0;
75 
76 return overtimePay;
77 }
```

# Program Output with Example Input Shown in Bold

How many hours did you work? 48[Enter]
Base pay $ 902.00
Overtime pay $ 270.60
Total pay $1172.60

Let's take a closer look at the program. Three global constants are defined in lines 7, 8, and 9. The PAY_RATE constant is set to the employee's hourly pay rate, which is 22.55. The BASE_HOURS constant is set to 40.0, which is the number of hours an employee can work in a week without getting paid overtime. The OT_MULTIPLIER constant is set to 1.5, which is the pay rate multiplier for overtime hours. This means that the employee's hourly pay rate is multiplied by 1.5 for all overtime hours.

Because these constants are global and are defined before all of the functions in the program, all the functions may access them. For example, the getBasePay function accesses the BASE_HOURS constant in lines 53 and 54 and accesses the PAY_RATE constant in lines 54 and 56. The getOvertimePay function accesses the BASE_HOURS constant in line 70 and all three constants in line 73.

# Local and Global Variables with the Same Name

You cannot have two local variables with the same name in the same function. This applies to parameter variables as well. A parameter variable is, in essence, a local variable. So, you cannot give a parameter variable and a local variable in the same function the same name.